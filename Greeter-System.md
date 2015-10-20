# Greeting System
## Overview
Unfortunately this system takes some explanation, but I think you'll agree with me that this is a very nice system.
It's broken up into two sections: **UserGroups** and **GreetingGroups**.
Basically what you do is create a bunch of GroupIDs, and give each GroupID a Message.   
Note that 'default' is the GreetingGroup for UserGroups who do not have GreetingGroups.
_example:_   
```
"Admin" : "Hello, master"   
"Mod"   : "Hey man, what's up?"   
"default" : "Hi, thanks for coming into the channel"  
```
_format:_   
```
GroupID : Message   
```
Now, whenever someone in GreetingGroup1 (Admin) comes into the channel, the bot will reply "Hello, master".  
When GreetingGroup2 (Mod) joins, the bot will say "Hey man, what's up?"   
etc..   
Set up as many greeting groups as you want.   
You can also set multiple messages for GreetingGroups! The bot will randomly pick one of the messages.   
_example:_   
```
"Custom" : "To anyone in the 'Custom' group who comes in.."   
"Custom" : "The bot might say this greeting message"   
"Custom" : "Or it might say this message!"   
```
Then, you create a bunch of Users, and give each User a GroupID.   
_example:_   
```
"a5vAstra" : "Admin"
"a5vBot" : "Mod"
"TheBigShakuna" : "Mod"
"LittleChook" : "Mod"
```
_format:_   
```
User : GroupID
```
Everyone who comes in will get checked against all your UserGroups.   
If they have a GroupID assigned, then the bot will attempt to find GreetingGroup message(s) related to that GroupID.   
If there are multiple, one will be randomly selected and used.   
*** 

## Usage
### Intro   
GUI, as of v151001, isn't currently available,   
So you'll be entering in new commands using !commands.   
For the add/modify commands, you'll be entering in a key and a val.   
What the key means and what the val means are different depending on if you're adding/modifying a UserGroup or a GreetingGroup.   

**UserGroup**   
`key: <username>`   
`val: <groupID>`

**GreetingGroup**   
`key: <groupID>`   
`val: <message>`   

### Add   
```
^!greeter(?:add|modify) (?<type>UserGroup|GreetingGroup) (?<key>\\w+) (?<val>.+)$"
```
`!greeteradd UserGroup a5vAstra Admin`   
`!greeteradd UserGroup TheBigShakuna Mod`   
`!greeteradd UserGroup LittleChook Mod`   
`!greeteradd GreetingGroup Admin hello, my master`   
`!greeteradd GreetingGroup Mod Hey man, what's up?`   


### Remove   
```
^!greeter(remove) (?<type>UserGroup|GreetingGroup) (?<key>\\w++)$
```
`!greeterremove UserGroup a5vAstra`   
`!greeterremove GreetingGroup Admin`