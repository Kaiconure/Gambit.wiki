# Symbols
The following is a listing of the top-level symbols available for use in your gambits._**

  - _**a10-a15** (mob)_ - Alliance #1, members 0-5. Only available when you have an alliance.
  - _**a20-a25** (mob)_ - Alliance #2, members 0-5. Only available when you have an alliance with two other parties.
  - _**actionType** (string)_ - The type of action currently being executed. This will be either `idle`, `pull`, `battle`, `resting`, `mounted`, or `dead`.
  - _**bt** (mob)_ - The mob that you are currently engaged with. Usually  (but not always) the same as `<bt>` in-game.
  - _**const** (table)_
  - _**constants** (table)_
  - _**cursor** (mob)_ - The mob that your in-game target cursor is currently positioned on.
  - _**game_info** (table)_
  - _**game_time** (table)_ - A table with the following properties available:

    - `day` - The id of the current day. Refer to days.lua.
    - `day_element` - One of `Fire`, `Ice`, `Wind`, `Earth`, `Lightning`, `Water`, `Light`, or `Dark`. Refer to elements.lua.
    - `day_name` - The name of the current Vana'diel day (`Firesday`, `Earthsday`, `Watersday`, `Windsday`, `Iceday`, `Lightningday`, `Lightsday`, or 
`Darksday`). Refer to days.lua.
    - `hour` - The current Vana'diel hour.
    - `minute` - The minute within the current Vana'diel hour.
    - `tomorrow` - The id of the next day after today (tomorrow). Refer to days.lua.
    - `yesterday` - The id of the day before today (yesterday). Refer to days.lua.

  - _**jobPoints** (number)_ - The number of job points you have. This has the potential to be unreliable immediately after an addon load (`//lua r gambit`), as it is dependent on a network packet.
  - _**me** (mob)_ - This is a reference to yourself.
  - _**meritPoints** (number)_ - The number of merit points you have. This has the potential to be unreliable immediately after an addon load (`//lua r gambit`), as it is dependent on a network packet.
  - _**mob_time** (number)_
  - _**mobTime** (number)_
  - _**moon_phase** (table)_
  - _**moon_phase_id** (number)_
  - _**moon_phase_name** (table)_ - One of `New Moon`, `Waxing Crescent`, `First Quarter Moon`, `Waxing Gibbous`, `Full Moon`, `Waning Gibbous`, `Last Quarter Moon`, or `Waning Crescent`. Refer to moon_phases.lua.
  - _**p0-p5** (table)_
  - _**party_count** (number)_ - The number of members in your party (including trusts). This will result in `1` if you are playing solo.
  - _**party_leader** (mob)_ - The leader of your party. This will always be you (`me`) when playing solo.
  - _**party_weapon_skill** (table)_ - The weapon skill that is active on your current target, if it's still within the skillchaining window. Typically used in conjunction with a variant of the `partyUsingWeaponSkill` function.
    - `name` - The name of the weapon skill, such as `Tachi: Kasha`, `Ascetic's Fury`, or `Savage Blade`.
    - `skillchains` - The list of skillchain elements associated with this weapon skill, as shown in the description.
  - _**pet** (mob)_ - Your pet/avatar/puppet/luopan, if any.
  - _**pinfo** (table)_
  - _**self** (mob)_ - Yourself. The same as `me`.
  - _**settings** (table)_
  - _**skillchain** (table)_ - The skillchain that is active on your current target, if any. Typically used with a variant of the `skillchaining` function.
    - `name` - The name of the skillchain, such as `Light`, `Darkness`, or `Fusion`.
  - _**state_time** (number)_ - The number of seconds Gambit has been in the current action state (`battle`, `pull`, etc).
  - _**strategy** (string)_
  - _**t** (mob)_ - The mob that you are currently engaged with  (_not_ the same as `<t>` in-game; more closely related to `<bt>`). May be used interchangeably with `bt`. In Gambit, the `cursor` symbol is most closely related to `<t>`.
  - _**time** (number)_ - This is the number of seconds (fractional) since some consistent reference time in the past when Gambit was first loaded. The specific value is irrelevant, and it should only be used to measure intervals between two time values. Generally speaking, you should _not_ really have to worry about this.
  - _**vars** (table)_
  - _**weather** (table)_
  - _**weather_element** (string)_ - One of `Fire`, `Ice`, `Wind`, `Earth`, `Lightning`, `Water`, `Light`, `Dark`, or `None`. Refer to elements.lua.
  - _**weather_id** (number)_
  - _**zone** (table)_
  - _**zone_id** (number)_
  - _**zone_name** (string)_
  - _**zone_search** (string)_