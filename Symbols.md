# Symbols
The following is a listing of the top-level symbols available for use in your gambits._**

  - **a10-a15** _[[mob|types/mob]]_ - Alliance #1, members 0-5. Only available when you have an alliance.
  - **a20-a25** _[[mob|types/mob]]_ - Alliance #2, members 0-5. Only available when you have an alliance with two other parties.
  - **actionType** _string_ - The type of action currently being executed. This will be either `idle`, `pull`, `battle`, `resting`, `mounted`, or `dead`.
  - **bt** _[[mob|types/mob]]_ - The mob that you are currently engaged with. Usually  (but not always) the same as `<bt>` in-game.
  - **const** _table_
  - **constants** _table_
  - **cursor** _[[mob|types/mob]]_ - The mob that your in-game target cursor is currently positioned on.
  - **game_info** _table_
  - **game_time** _table_ - A table with the following properties available:

    - `day` - The id of the current day. Refer to days.lua.
    - `day_element` - One of `Fire`, `Ice`, `Wind`, `Earth`, `Lightning`, `Water`, `Light`, or `Dark`. Refer to elements.lua.
    - `day_name` - The name of the current Vana'diel day (`Firesday`, `Earthsday`, `Watersday`, `Windsday`, `Iceday`, `Lightningday`, `Lightsday`, or 
`Darksday`). Refer to days.lua.
    - `hour` - The current Vana'diel hour.
    - `minute` - The minute within the current Vana'diel hour.
    - `tomorrow` - The id of the next day after today (tomorrow). Refer to days.lua.
    - `yesterday` - The id of the day before today (yesterday). Refer to days.lua.

  - **jobPoints** _number_ - The number of job points you have. This has the potential to be unreliable immediately after an addon load (`//lua r gambit`), as it is dependent on a network packet.
  - **me** _[[mob|types/mob]]_ - This is a reference to yourself.
  - **meritPoints** _number_ - The number of merit points you have. This has the potential to be unreliable immediately after an addon load (`//lua r gambit`), as it is dependent on a network packet.
  - **mob_time** _number_
  - **mobTime** _number_
  - **moon_phase** _table_
  - **moon_phase_id** _number_
  - **moon_phase_name** _table_ - One of `New Moon`, `Waxing Crescent`, `First Quarter Moon`, `Waxing Gibbous`, `Full Moon`, `Waning Gibbous`, `Last Quarter Moon`, or `Waning Crescent`. Refer to moon_phases.lua.
  - **p0-p5** _[[mob|types/mob]]_
  - **party_count** _number_ - The number of members in your party (including trusts). This will result in `1` if you are playing solo.
  - **party_leader** _[[mob|types/mob]]_ - The leader of your party. This will always be you (`me`) when playing solo.
  - **party_weapon_skill** _table_ - The weapon skill that is active on your current target, if it's still within the skillchaining window. Typically used in conjunction with a variant of the `partyUsingWeaponSkill` function.
    - `name` - The name of the weapon skill, such as `Tachi: Kasha`, `Ascetic's Fury`, or `Savage Blade`.
    - `skillchains` - The list of skillchain elements associated with this weapon skill, as shown in the description.
  - **pet** _[[mob|types/mob]]_ - Your pet/avatar/puppet/luopan, if any.
  - **pinfo** _table_
  - **self** _[[mob|types/mob]]_ - Yourself. The same as `me`.
  - **settings** _table_
  - **skillchain** _table_ - The skillchain that is active on your current target, if any. Typically used with a variant of the `skillchaining` function.
    - `name` - The name of the skillchain, such as `Light`, `Darkness`, or `Fusion`.
  - _**state_time** (number)_ - The number of seconds Gambit has been in the current action state (`battle`, `pull`, etc).
  - **strategy** _string_
  - **t** _[[mob|types/mob]]_ - The mob that you are currently engaged with  (_not_ the same as `<t>` in-game; more closely related to `<bt>`). May be used interchangeably with `bt`. In Gambit, the `cursor` symbol is most closely related to `<t>`.
  - **time** _number_ - This is the number of seconds (fractional) since some consistent reference time in the past when Gambit was first loaded. The specific value is irrelevant, and it should only be used to measure intervals between two time values. Generally speaking, you should _not_ really have to worry about this.
  - **vars** _table_
  - **weather** _table_
  - **weather_element** _string_ - One of `Fire`, `Ice`, `Wind`, `Earth`, `Lightning`, `Water`, `Light`, `Dark`, or `None`. Refer to elements.lua.
  - **weather_id** _number_
  - **zone** _table_
  - **zone_id** _number_
  - **zone_name** _string_
  - **zone_search** _string_