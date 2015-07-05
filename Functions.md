# Player
`pl:RP_IsAdmin()` - Returns true if they are admin

`pl:SellDoors(left)` - Sells all doors (Left = If the player has left the server)

`pl:SellVehicles(left)` - Sells all vehicles (Left = If the player has left the server)

`pl:CountDoors()` - Returns the amount of doors that the player owns

`pl:OwnedDoors()` - Returns a table of the owned doors

`pl:OwnedVehicles()` - Returns a table of the owned vehicles

`pl:CountVehicles()` - Returns the amount of vehicles that the player owns

`pl:CountShipments()` - Returns the amount of vehicles that the player 

`pl:OwnedShipments()` - Returns a table with shipments owned buy the player

# Entity
`ent:SetPlayerOwner(ply)` - Makes the entity owned by a specific player (ply = Player to be owner)

`ent:SetWorldOwner()` - Makes the entity owned by the world

`ent:SetSharedOwner()`

`ent:IsOwnable()` - Returns if entity is ownable by a player

`ent:IsDoor()` - Returns if the entity is a door

`ent:AllowedToOwn(ply)` - Makes the entity possible to own by a specific player (ply = player able to own)

`ent:GetDoorOwner()` - Returns the owner of the door

`ent:OwnedBy(ply)`

`ent:Owned()` - Return true if the entity is owned


# MetaTable
`meta:GetCash()` - Returns the amount of cash that the player has

`meta:GetBank()` - Returns the amount of cash in the players bank

`meta:SetCash(amount)` - Sets the players cash (amount = Amount of cash)

`meta:AddCash(amount)` - Adds a specific amount of cash to a player (amount = Amount of cash)

`meta:TakeCash(amount)` - Takes a specific amount of cash from a player (amount = Amount of cash)

`meta:SetBank(amount)` - Sets a players bank to a specific amount (amount = Amount of cash)

`meta:AddBank(amount)` - Adds a specific amount to a players bank (amount = Amount of cash)

`meta:TakeBank(amount)` - Take a specific amount of money from a players bank (amount = Amount of cash)

`meta:AddAchievement(t)` - Give a player a specific achievement

`meta:UpdateAchievement(t,i,v)`

`meta:ResetAchievements()` - Reset a players achievment

`meta:GetAchievement(t,d)`

`meta:GetAchievementValue(t,i,d)`

`meta:Achieved(t)` - Returns true if player has a specific achievment

`meta:GetTeam()` - Returns the players team

`meta:IsTeam(str)` - Returns true if the player is a specific team (str = Name of team)

`meta:GetTeamValue(value,default)`

`meta:GetValue(id,default)`

`meta:SetValue(id,value)`

`meta:GetValue(id, default)`

`meta:ShowMenu()` - Shows the (f3) menu

`meta:CloseMenu()` - Closes the (f3) menu

`meta:SetWanted(wanted,reason,noauto)`

`meta:Arrest()` - Arrests a specific player

`meta:Unarrest()` - Unarrests a specific player

