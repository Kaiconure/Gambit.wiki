# Functions
## waitSkillchain([seconds])<br>waitSC([seconds])

### Parameters
- `seconds` _number_ - The number of seconds to wait, capped at ~8 seconds for skillchaining purposes. If no value is provided, the configured skillchain delay will be used instead.

### Returns
Returns the actual wait duration on success.

### Description
Provides a mechanism for spacing out weapon skills for skillchaining purposes. Instead of waiting for a fixed number of seconds, this allows you to set the total time between weapon skills regardless of how much has elapsed already.

#### See also: [[partyUsingWeaponSkill|functions/partyUsingWeaponSkill]], [[skillchaining|functions/skillchaining]], [[waitSkillchainWithAbility|functions/waitSkillchainWithAbility]]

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
