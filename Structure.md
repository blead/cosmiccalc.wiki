# Data Structure

## General
Each part is simply an object with specific name/value pairs used to represent stats. We will refer to these name/value pairs as **properties**.

All data entries have unique IDs. These are used by the application to efficiently organize and access data. IDs are also used to encode builds into text format.

## Groups
A group object separates a file into segments and gives parts under them some specific properties.

### Properties
- `group` (string): Group name
- `prefixID` (string): Unique value representing the group. All parts under the group will have their IDs prefixed by this value (to avoid ID collisions between groups).
- `commonStat` (object): All parts under the group will have properties contained in this object unless overridden.

### Example
```
{group:"S Land",prefixID:"LS",commonStat:{size:"S",type:"l"}}
```
This is a group named `"S Land"`, with prefix ID `"LS"`. All parts under this group have `size: "S"` and `type: "l"` unless overridden.

## Parts
Most part types share common properties (sometimes with different purposes). Some properties are used only in some specific constraints. Refer to part-specific sections for more information.

### Properties
- `id` (number): Unique value representing the part. In the same group, no parts should have the same ID.
- `name` (string): Part name.
- `type` (string): If the part is a BD, this specifies its type. Otherwise, only types included in the string can equip the part.
  - `"l"`: Land
  - `"a"`: Air
  - `"c"`: Artillery
  - `"s"`: Support
- `size` (string): Part size.
  - `"SS"`
  - `"S"`
  - `"M"`
  - `"L"`
  - `"LL"`
- `cost` (number): Part cost.
- `capa` (number): Part capacity.
- `hp` (number): HP
- `str` (number): STR
- `tec` (number): TEC
- `wlk` (number): WLK
- `fly` (number): FLY
- `tgh` (number): TGH
- `comment`
- `tunable`
- `slot`
- `wbid` (number): (BDs only) ID of default WB.
- `joint`
- `builtin`
- `auraSystem`
- `auraStat`
- `maxlevel`
- `addlevel`
- `cartridge` (object): (BDs only) Cartridge data.
  - `hpup`
  - `lv1`
  - `lv6`
  - `lv9`
- `fixedParts`
- `main`
- `sub`

## Cartridges

## Wonder Bits

## Tune Ups & Materials

## Notes
- IDs can actually be either numbers or strings. Pick the choice which makes the data clear/explicit and also try to maintain consistency. When in doubt, look for similar data entries.
