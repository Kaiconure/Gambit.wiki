# Functions
## partyUsingWeaponSkill([names])<br>partyUsingWeaponSkill2([names])

### Parameters
- `names` _string array_ - The list of weapon skill names to check. If no names are specified, any weapon skill will be detected.

### Returns
Returns truthy when a matching weapon skill is detected.

### Side-effects
On success, the following context symbols become available:

 - `party_weapon_skill` _[[weapon_skill|types/weapon_skill]]_ - The weapon skill that that was matched.
 - `skillchain` _[[skillchain|types/skillchain]]_ - The resulting skillchain, if the weapon skill triggered a skillchain.

### Description
Determines if a weapon skill of a matching name is active. The "2" variant only returns true if the skillchain delay has elapsed.

#### See also: [[skillchaining|functions/skillchaining]], [[waitSkillchain|functions/waitSkillchain]], [[waitSkillchainWithAbility|functions/waitSkillchainWithAbility]]

### Samples
```
{
  "when": [
      "partyUsingWeaponSkill('Tachi: Kasha') and not skillchaining()",
      "canUseWeaponSkill('Tachi: Shoha')"
  ],
  "commands": [
    "useWeaponSkill()"
  ]
}
```
