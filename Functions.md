# Player
`pl:RP_IsAdmin()` - Returns true if they are admin

`pl:SellDoors(bool left)` - Sells all doors (Left = If the player has left the server)

`pl:SellVehicles(bool left)` - Sells all vehicles (Left = If the player has left the server)

`pl:CountDoors()` - Returns the amount of doors that the player owns

`pl:OwnedDoors()` - Returns a table of the owned doors

`pl:OwnedVehicles()` - Returns a table of the owned vehicles

`pl:CountVehicles()` - Returns the amount of vehicles that the player owns

`pl:CountShipments()` - Returns the amount of vehicles that the player 

`pl:OwnedShipments()` - Returns a table with shipments owned buy the player

`pl:GetCash()` - Returns the amount of cash that the player has

`pl:GetBank()` - Returns the amount of cash in the players bank

`pl:SetCash(amount)` - Sets the players cash (amount = Amount of cash)

`pl:AddCash(amount)` - Adds a specific amount of cash to a player (amount = Amount of cash)

`pl:TakeCash(amount)` - Takes a specific amount of cash from a player (amount = Amount of cash)

`pl:SetBank(amount)` - Sets a players bank to a specific amount (amount = Amount of cash)

`pl:AddBank(amount)` - Adds a specific amount to a players bank (amount = Amount of cash)

`pl:TakeBank(amount)` - Take a specific amount of money from a players bank (amount = Amount of cash)

`pl:AddAchievement(table achievement)` - Give a player a specific achievement

`pl:UpdateAchievement(table achievement, any index, any value)` -- Updates a specific achievement for a specific player

`pl:ResetAchievements()` - Reset a players achievements

`pl:GetAchievement(table achievement, any default)` -- Returns achievement table for specific achievement on a specific player, or default if not exists

`pl:GetAchievementValue(table achievement, any index, any default)` -- Returns a specific value for a specific achievement on a specifical player, or default if not exists

`pl:Achieved(table achievement)` - Returns true if player has a specific achievment

`pl:GetTeam()` - Returns the players team

`pl:IsTeam(string teamname)` - Returns true if the player is a specific team (str = Name of team)

`pl:GetTeamValue(any value, any default)`

`pl:GetValue(any id, any default)`

`pl:SetValue(any id, any value)`

`pl:GetValue(any id, any default)`

`pl:ShowMenu()` - Shows the (F3) menu

`pl:CloseMenu()` - Closes the (F3) menu

`pl:SetWanted(bool wanted, string reason, bool noauto)`

`pl:Arrest()` - Arrests a specific player

`pl:Unarrest()` - Unarrests a specific player

# Entity
`ent:SetPlayerOwner(entity ply)` - Makes the entity owned by a specific player (ply = Player to be owner)

`ent:SetWorldOwner()` - Makes the entity owned by the world

`ent:SetSharedOwner()`

`ent:IsOwnable()` - Returns if entity is ownable by a player

`ent:IsDoor()` - Returns if the entity is a door

`ent:AllowedToOwn(entity ply)` - Makes the entity possible to own by a specific player (ply = player able to own)

`ent:GetDoorOwner()` - Returns the owner of the door

`ent:OwnedBy(entity ply)`

`ent:Owned()` - Return true if the entity is owned