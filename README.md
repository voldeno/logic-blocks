# Voldeno logic blocks

The block library executed by the Voldeno hub. A block is a small program with
named terminals; users wire blocks together on a canvas in the app and the hub
runs the resulting graph.

## Repository layout

```
blocks/<provider>/<version>/<block>/    definition.json, code.vldn, en.json, pl.json
tests/<provider>/<version>/<block>/     *.yaml test scenarios
events/                                 event message translations
```

The folder path is the block identity: `blocks/vldn/1/relay` is provider `vldn`,
version `1`, name `relay`. Renaming a folder renames the block, so don't.

## Anatomy of a block

| File | Contents |
| --- | --- |
| `definition.json` | terminals, configuration, state, block group |
| `code.vldn` | the logic, written in Volang |
| `en.json`, `pl.json` | display names and descriptions for every id above |

### Groups

| Group | Purpose | Terminals |
| --- | --- | --- |
| `input` | brings a hardware register, schedule or operation mode into the graph | outputs only |
| `process` | logic and control | inputs and outputs |
| `output` | writes to a hardware register or operation mode | inputs only |
| `driver` | implements an abstract block (see below) | none |

### definition.json

```json
{
  "name": "Relay",
  "group": "output",
  "ioType": "register",
  "widget": true,
  "inputs":  [ { "id": "state", "abbrev": "S", "type": "BOOLEAN", "default": "false" } ],
  "outputs": [],
  "config":  [ { "id": "invert", "type": "BOOLEAN", "default": "false" } ],
  "state":   [ { "id": "last_ts", "type": "NUMBER", "default": "0" } ]
}
```

- Terminal types are `NUMBER`, `BOOLEAN` or `STRING`. Config adds `ENUM`,
  `SCHEDULE`, `OPERATION_MODE` and `BLOCK_REF` (see
  [Gateways](#gateways-and-the-blocks-bound-to-them)), state adds `ARRAY`.
- `default` is **always a string**, even for numbers and booleans.
- `abbrev` is the label drawn on the terminal, max 4 characters. Ids are max 32
  characters with no whitespace, unique within their list.
- `ioType` is `register`, `scheduler`, `operation_mode` or `constant`, and which
  ones are allowed depends on the group. `scheduler` also makes a block run
  periodically, driven by an `extern fn std::next_activation_at()` in its code.
- `widget: true` lets the user expose the block in the mobile app, where its
  inputs become controls and its outputs become readouts.
- Config entries can also carry `unit`, `min`, `max`, `values` (for `ENUM`),
  `visibleWhen` and `validation.rules` (`gte`, `lte`, `gt`, `lt`, `eq`, `neq`,
  `required`, compared against a `value` or another `configId`).

## Writing code.vldn

A block script runs whenever something happens to the block:

- a connected input changes — `input::channel()` returns that input's id and
  `input::value()` its value
- its configuration changes — `input::channel()` returns `"config_change"`
- a timer the block set itself fires — `input::channel()` returns `"callback"`
- a `scheduler` block reaches its next activation — `input::channel()` is empty

Everything the script needs is read explicitly: `input::get("id")`,
`config::get("id")`, `state::get("id")`, and results go out through
`output::set("id", value)`. State is the only thing that survives between runs.

Other functions used across the library: `callback::set` / `callback::clear`,
`time::now` / `time::uptime`, `math::*`, `str::*`, `json::get`, `array::*`,
`map::*`, `http::*`, `tcp::*`, `schedule::*`, `operation_mode::*`, `std::print`.

Things that bite:

- A state variable keeps the type of its default. `"0"` is an integer and
  silently truncates decimals - use `"0.0"` when you store fractions. Outputs
  keep whatever number they are given.
- `state::set` on an id that is not declared in `definition.json` aborts the run.
- Only one timer can be pending per block. `callback::set(ms, "fn_name")`
  replaces nothing, so `callback::clear()` first, and the target must be an
  `extern fn` or the compiler will drop it.
- An `ENUM` config reaches the script as the index of the selected value, a
  `SCHEDULE` config as a schedule id.
- Arithmetic on a decimal stays decimal, and `str::fmt` then renders it as
  `22.500000`. `math::int` turns a number (or a boolean) into a whole one, and
  `str::num_fmt(value, decimals)` prints one with the precision a device wants.
- Write the header names you pass to `http::set_header` canonically - `Host`,
  `Content-Type`, not `host` or `content-type`. Some devices accept nothing
  else, and the app normalises to that form anyway. A device that insists on an
  unusual spelling has to be reached with `tcp::*`.

## Abstract blocks and implementations

An **abstract block** holds logic that is the same for every device of a kind;
an **implementation block** (group `driver`) knows how to talk to one particular
device. The user picks the implementation for a block instance in the app, on the
socket drawn under an abstract block.

Abstract side - a normal block, plus `"abstract": true`:

```json
{ "name": "Air conditioner", "group": "process", "abstract": true, ... }
```

```
temp = std::invoke("read_temperature", "indoor")
```

Implementation side - no terminals of its own, pointing at the abstract block it
implements with the abstract block's provider, version and folder name:

```json
{
  "name": "Air conditioner : Daikin",
  "group": "driver",
  "interface": { "provider": "vldn", "version": 1, "name": "air_conditioner" },
  "config": [ { "id": "host", "type": "STRING", "default": "" } ]
}
```

```
extern fn read_temperature(sensor) {
    // talk to the unit
    return 21.5
}
```

What crosses the boundary:

- **Arguments and the return value** of the call. The implementation must declare
  at least as many parameters as are passed, or the call fails.
- **State**, which both sides share: the implementation reads and writes the
  abstract block's state variables. Since a function returns a single value, this
  is how an implementation reports several readings back.
- **Config is not shared.** Each side sees its own, so device settings like an
  address or a protocol variant belong to the implementation.
- Implementations **cannot read inputs or write outputs** - terminals stay with
  the abstract block.

### Implementation state

A block instance has a single state object, and an implementation declares into
that same object rather than getting one of its own. So an implementation can
keep whatever bookkeeping its device needs, but every state id in a `driver`
descriptor has to start with `drv_`, and no other block may use that prefix:

```json
{ "state": [ { "id": "drv_last_frame", "type": "NUMBER", "default": "0" } ] }
```

That way the abstract block's slots and the implementation's can never collide,
and both sides still read and write them with plain `state::get` / `state::set`.

Implementations execute inside `std::invoke`, inside their own completions and,
when scheduled, on their own activations. A call that finds no attached
implementation, or a name the implementation does not declare, aborts the rest
of the run - so write the outputs you care about before invoking, and keep the
set of functions small and stable.

### Scheduled implementations

An implementation with `"ioType": "scheduler"` is activated periodically, so
anything device specific - polling for state, keeping a session alive - stays
with it, together with the config that tunes it. It declares two functions:

- `extern fn std::next_activation_at()` returns the timestamp of the next
  activation, or `0` for none. `time::now()` activates it right away.
- `extern fn std::on_activation()` runs at that time. Its return value means
  the same as a completion's (see below).

The runtime keeps the timestamps in the shared state, so the implementation
declares `drv_next_activation_ts` and `drv_last_activation_ts` (`NUMBER`,
default `"0"`). `drv_last_activation_ts` being `0` tells the first activation
apart.

### Register implementations

An implementation with `"ioType": "register"` and `ioRegisterFilters` is bound
to a module register, picked in the editor like for an output block. Calling
`register::set(value)` from any of its functions writes that register once the
function returns successfully; a function that does not call it writes nothing.
`blocks/vldn/1/relay_light` switches a lamp on a module relay this way.

When the implementation declares `extern fn register::on_change(slot, value)`, it
is also called whenever the module reports a value of that register, with
`"default"` as the slot, whoever changed it. The implementation's own writes come
back this way too, so it should return `0` when nothing is new.

### Implementations that read registers

An implementation reads module registers through named slots, whatever its
`ioType`. Each is picked in the editor, from the registers its filters allow:

```json
"registers": [
  { "id": "temperature", "required": true,  "ioRegisterFilters": [ ... ] },
  { "id": "humidity",    "required": false, "ioRegisterFilters": [ ... ] }
]
```

A value arriving from the module calls `extern fn register::on_change(slot,
value)`, whose return value means the same as a completion's (see below). The
value is what the module sent: 0 or 1 for binary inputs, the reading times 1000
for the others. The locale files name the slots in a `registers` list.
The id `default` is reserved for the register an implementation writes.
`blocks/vldn/1/climate_register` is an example.

### Devices that answer later

`http::call`, `klap::call` and the `tcp::*` functions only send; the answer
arrives later, in a separate run. The completion belongs to the implementation:
an `extern fn http::on_response(status, body, headers)` or
`extern fn klap::on_response(status, body)` declared there runs there,
with the same shared state and its own config, and it does not consume the
block's timer. So a function invoked over a network can only report that the
request is on its way, and needs a way to decline while an earlier exchange is
still running.

The return value of the completion, or of `std::on_activation`, decides what
happens next:

| Return | Meaning |
| --- | --- |
| `0` | the implementation's business only - a command acknowledged, or one step of an exchange it is about to continue |
| non-zero | the shared state holds fresh readings |

On non-zero the runtime calls `extern fn std::on_driver_update()` on the
abstract block, if it declares one. That hook is the only way an implementation
reaches back into its block, and it carries nothing: the readings are already in
the shared state, so the hook just turns them into outputs.

`blocks/vldn/1/air_conditioner` is a worked example - its header comment is the
contract every air conditioner implementation has to satisfy, and
`blocks/vldn/1/daikin_brp069` satisfies it over the local network. The same goes
for `blocks/vldn/1/light` and `blocks/vldn/1/tapo_light`, which drives TP-Link
Tapo bulbs over KLAP.

### Input from the app

An input run does not tell whether a wire or the app wrote the value. A block that
has to know declares `extern fn std::on_app_input(channel)`. The runtime calls it
right before every value the app writes to an input of a process block, and the
block's normal run follows. The hook is there to set the state: outputs it sets are
not passed on. Older firmware never calls it, so the block has to work without it too.

A wire can repeat a value that did not change. A block that sends commands has to
compare the input with what it last saw, as `blocks/vldn/1/alarm_partition` does.

### Connections that stay open

A block or a driver can keep a `tcp::*` connection and use `callback::set` at the
same time. The timer and the connection are independent: data is delivered while a
timer is pending, and `callback::clear` stops the timer only. The same goes for the
answers of `http::call`, `klap::call` and `tcp::oneshot`. Runs of one block never
overlap, so neither has to guard its state against the other.

`tcp::send(data, "")`, with an empty callback name, asks for no report of the sending.

## Gateways and the blocks bound to them

One device can stand behind many blocks: an alarm panel has hundreds of inputs, a
sensor hub dozens of sensors, and both allow a single connection. Such a device
gets one **gateway** block, which owns the connection. The others are bound to it
by a config of type `BLOCK_REF`, picked from a list in the editor:

```json
{
  "id": "panel", "type": "BLOCK_REF", "default": "",
  "target": { "provider": "vldn", "version": 1, "name": "alarm_panel" }
}
```

`target` says which block may be picked. A block or an implementation can be
bound to one gateway: the first `BLOCK_REF` in its config counts.

Upwards, the gateway publishes **readings** and the bound blocks read them:

- `gateway::publish(kind, key, value)` publishes one reading. The key is a
  number or a text, for example `gateway::publish("temperature", device_id, 21.5)`.
- `gateway::publish_bits(kind, bytes)` publishes a whole bitmap at once. The
  readings are numbered from 1, starting with the lowest bit of the first byte.
- `gateway::read(kind, key, fallback)` returns a reading in a bound block. The
  fallback is returned when there is no such reading, or no gateway is picked.

`gateway::read` also subscribes to the reading. When it changes, `extern fn
gateway::on_update()` runs on the reader, and it also runs once after every
deployment. So fetch every reading on every run, before the first `return`. In an
implementation the return value of the hook means the same as a completion's. The
hook is optional: a reader without it is not told about changes.

Both the gateway block and its implementation can publish; the readings belong to
the block either way.

Downwards, `gateway::invoke("fn_name", args...)` calls an `extern fn` of the
gateway block. The call is queued, so it returns only whether it was accepted -
`false` when no gateway is picked. The outcome has to come back as a reading.

A bound block never learns which implementation the gateway has. That is what
makes a new alarm panel a matter of one new implementation of `alarm_panel`.

| Gateway | Bound blocks |
| --- | --- |
| `alarm_panel` | `alarm_partition`, `alarm_input`, `alarm_output`, `motion_alarm_input`, `door_window_alarm_input` |
| `tapo_hub` | `motion_tapo_t100`, `door_window_tapo_t110`, `climate_tapo_t31x` |

The header comments of the two gateways list the readings and functions they offer.

## Checks

```sh
validator --resources blocks      # definitions and translations
logic_tests_runner --resources .  # scenario tests
```

Both run on every pull request from the `ghcr.io/voldeno/checker` image.

A test is a yaml file with a `config` map and a list of `steps`. Available
actions are `set_inputs`, `assert_outputs`, `wait` (`duration_ms`),
`assert_output_range` (`output` with `gt`, `gte`, `lt`, `lte` or `neq`) and
`capture_output` (`output` and `as`, referenced later as `$name`):

```yaml
name: "input high"

config:
  limit: 11.0

steps:
  - action: "set_inputs"
    inputs:
      input: true
      value: 10.9
  - action: "assert_outputs"
    comment: "Below the limit"
    expected_outputs:
      output: true
```

Abstract blocks and implementations can only be compile checked: the runner
cannot attach an implementation to a block, nor answer its requests, so any
scenario that reaches `std::invoke` fails. The sensor blocks work without an
implementation too, so their wired inputs can be tested.
