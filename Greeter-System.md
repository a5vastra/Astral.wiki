# Greeting System
Unfortunately this system takes some explanation, but I think you'll agree with me that this is a very nice system.
It's broken up into two sections: **UserGroups** and **GreetingGroups**.
Basically what you do is create a bunch of GreetingGroups, and give each GreetingGroup a message.   
example:   
* GreetingGroup1: "Admin" : "Hello, master"   
* GreetingGroup2: "Mod"   : "Hey man, what's up?"   
* GreetingGroup3: "default" : "Hi, thanks for coming into the channel"   
Now, whenever someone in GreetingGroup1 (Admin) comes into the channel, the bot will reply "Hello, master".  
When GreetingGroup2 (Mod) joins, the bot will say "Hey man, what's up?"   
etc..   
Set up as many greeting groups as you want.

more later

## UserGroups   
`key: <username>`   
`val: <groupID>`   

## GreetingGroups   
`key: <groupID>`   
`val: <message>`   

***

