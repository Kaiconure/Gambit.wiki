# Functions
## skillchaining([names])<br>skillchaining2([names])

### Parameters
- `names` _string array_ - The list of skillchain names to check. If no names are specified, any skillchain will be detected.

### Returns
Returns truthy when one a matching skillchain is detected.

### Side-effects
On success, the following context symbols become available:

 - `skillchain` _[[skillchain|types/skillchain]]_ - The skillchain that was matched.
 - `party_weapon_skill` _[[weapon_skill|types/weapon_skill]]_ - The weapon skill that triggered the skillchain.

### Description
Determines if a skillchain of a matching type is active. The "2" variant only returns true if the skillchain delay has ellapsed.

#### See also: [[partyUsingWeaponSkill|functions/partyUsingWeaponSkill]], [[waitSkillchain|functions/waitSkillchain]], [[waitSkillchainWithAbility|functions/waitSkillchainWithAbility]]

### Samples
```
{
  "when": [
      "skillchaining('Light')",
      "canUseWeaponSkill('Tachi: Fudo')"
  ],
  "commands": [
    "waitSkillchain()",
    "useWeaponSkill()"
  ]
}
```
