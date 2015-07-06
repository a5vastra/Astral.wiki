### enableDisable
	^!(?<endis>enable|disable) PointSystem$
`!enable pointSystem`   
`!disable pointSystem`   
_Enable/disable this system using a simple command._
***

### pointAward
	^!pointaward (?<name>\w+) (?<points>\d+)$
`!pointaward a5vastra 1`   
`!pointaward jmangroup 10`   
_Award (add) /points/ to pointAccount of /name/._
***

### pointRemove
	^!pointRemove (?<name>\w+) (?<points>\d+)$
`!pointremove a5vastra 1`   
`!pointremove jmangroup 10`   
_Remove (subtract) /points/ from pointAccount of /name/._
***

### pointSet
	^!pointset (?<name>\w+) (?<points>\d+)$
`!pointset a5vastra 1`   
`!pointset jmangroup 10`   
_Set /name/'s pointAccount's points to /points/._
***

### pointAwardAll
	^!pointawardall (?<points>\d+)$
`!pointawardall 1`   
`!pointawardall 10`   
_Award (add) /points/ to everyone currently in the stream_
***

### pointSettingsString
	^!pointsetting (?<settingName>(pointName)) (?<settingInfo>\w+)$
`!pointsetting pointname cookie`    
`!pointsetting pointname diamond`   
Changes your custom pointName to /settingInfo/.   
_Set one of your point settings._
***

### pointSettingsInteger
	^!pointsetting (?<settingName>(minimumMessagesRequired|minimumMinutesRequired|pointReward|followerRewardMultiplier)) (?<settingInfo>\d+)$
`!pointsetting minimummessagesrequired 5`   
Sets the minimumMessagesRequired for next auto-point to /settingInfo/.   
`!pointsetting pointreward 10`   
Sets the pointReward (how much viewers get from auto-points) to /settingInfo/.   
`etc`   
Sets /settingName/ to /settingInfo/. You get the picture.   
_Set your custom point name to /pointName/. The bot will use your custom name as much as it can._   
***

### pointGive
	^!pointgive (?<receiver>\w+) (?<points>\d+)$
`!pointgive a5vastra 1`   
`!pointgive jmangroup 10`   
_Subtracts /points/ from your account, and adds /points/ to /receiver/'s._
***

### pointCheck
	^!pointcheck(| (?<toCheck>\w+))$
`!pointcheck a5vastra`   
_Asks the bot to check /toCheck/'s current points._   