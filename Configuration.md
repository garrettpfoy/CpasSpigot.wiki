The configuration for CPAS is relatively simple, and is split into two major spots.

sql.yml --> Handles the database connection required of CPAS as of v3.0

config.yml --> Handles the RESTful API connection, and luckperms integration into CPAS



## SQL.YML

[Default SQL File](https://github.com/garrettpfoy/CpasSpigot/blob/master/src/main/resources/sql.yml)

**enabled:** true | 
Sets whether or not to use an external database, as of v3.0 this is necessary to run CpasSpigot

**host:** "EMPTY" |
This is the IP of the external database server

**port:** 0 |
Port of the external database server, mySQL's default port is:  3306

**databaseName:** | "EMPTY"
Name of the database

**username:** "EMPTY" |
Username of the user used to connect to the database

**password:** "EMPTY" |
Password of the user used to connect to the database

**table:** "EMPTY" |
Header used for CpasSpigot in the database 



## CONFIG.YML

[Default Configuration File](https://github.com/garrettpfoy/CpasSpigot/blob/master/src/main/resources/config.yml)

**apiUrl:** "EMPTY" | The API URL used to connect to a Restful Database

**apiKey:** "EMPTY" | Unique key used to authenticate with the API URL

**serverIP:** "EMPTY" | Minecraft Server's IP, used to authenticate with the API URL

**port:** "EMPTY" | Minecraft Server's Port, used to authenticate with the API URL

**groupsPrefix:** "EMPTY" | Not needed with luckperms, however is the prefix your permissions plugin uses

**usePrimaryGroups:** true | Boolean which defines whether or not CPAS will handle LuckPerms default grouping

**primaryGroups:** | Use the format `intRank: "groupName"` so 10: "member" would give =(e)='s the "member" group

**useNoGroup:** false | Whether or not to give a user a default group (deprecated with luckperms)

**noGroupGroup:** "default" | Deprecated due to luckperms, however the default group to give a user if they have no group

**useSecondaryGroups:** true | Defines whether or not to assign secondary ranks

**secondaryGroups:** | If the above value is true, define the ranks, and their group counterpart (see primaryGroups for format)

**useDsGroup:** true | Defines whether or not CPAS should handle giving DS groups/perks

**dsGroup:** ds | Define the groupname for dedicated supporters

**adminLevel:** | Defines the name of the minimum admin name & rank to be included in the admin array sent upon a ban

**overrideBanCommand:** true | Defines whether or not CPAS will handle the ban command

**banHistoryCount:** 5 | Deprecated, pass an entries amount with /banhistory [Player] [Amount]

**banRankThreshold:** 60 | Defines when an admin can no longer banned by lower ranked admins

