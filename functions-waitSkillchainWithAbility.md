# Functions
## waitSkillchainWithAbility([abilityCount])<br>waitSCWithAbility([abilityCount])

### Parameters
- `abilityCount` _number_ - The number of abilities to account for. Assumes one ability if not specified.

### Returns
Returns truthy if an ability was detected to wait for.

### Description
Similar to [[waitSkillchain|functions/waitSkillchain]], except additional time is provided for use of abilities.

#### See also: [[partyUsingWeaponSkill|functions/partyUsingWeaponSkill]], [[skillchaining|functions/skillchaining]], [[waitSkillchain|functions/waitSkillchain]]

### Samples
```
{
  "when": [
      "partyUsingWeaponSkill('Savage Blade') and not skillchaining()",
      "canUseWeaponSkill('Shijin Spiral')",
      "canUseAbility('Boost')"
  ],
  "commands": [
    "waitSkillchainWithAbility()",
    "useAbility(me)",
    "wait(1)",
    "useWeaponSkill()"
  ]
}
```
