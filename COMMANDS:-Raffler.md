#Raffler   
Subject to change, as the current remake doesn't have any raffler code yet.   

```
^!raffle ((?<key>Timer|Reward|Entry(|Fee)) (?<val>.+))+$
^!raffle (?<action>Start|End|Clear|Enter|Cancel)+$
```

Possible Settings:   
* Timer : \d+
* Reward : \d+
* EntryFee : \d+

Possible Actions:
* Start | End
* Clear
* Enter
* Cancel
* Claim