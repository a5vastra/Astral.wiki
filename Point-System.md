### enabledisable
`!disable pointsystem`
`!enable pointsystem`
_Use this to either enable or disable the PointSystem_

	^!(?<endis>enable|disable) PointSystem$

### pointAward
	^!pointaward (?<name>\w+) (?<points>\d+)$
### pointSet
	^!pointset (?<name>\w+) (?<points>\d+)$
### pointAwardAll
	^!pointawardall (?<points>\d+)$
### pointSettingsString
	^!pointsetting (?<settingName>(pointName)) (?<settingInfo>\w+)$
### pointSettingsInteger
	^!pointsetting (?<settingName>(minimumMessagesRequired|minimumMinutesRequired|pointRewardfollowerRewardMultiplier)) (?<settingInfo>\d+)$
### pointGive
	^!pointgive (?<receiver>\w+) (?<points>\d+)$
### pointCheck
	^!pointcheck(| (?<toCheck>\w+))$