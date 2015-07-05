# Player
pl:RP_IsAdmin() - Returns true if they are admin

pl:SellDoors(left) - Sells all doors (Left = If the player has left the server)

pl:SellVehicles(left) - Sells all vehicles (Left = If the player has left the server)

pl:CountDoors() - Returns the amount of doors that the player owns

pl:OwnedDoors() - Returns a table of the owned doors

pl:OwnedVehicles() - Returns a table of the owned vehicles

pl:CountVehicles() - Returns the amount of vehicles that the player owns

pl:CountShipments() - Returns the amount of vehicles that the player 

pl:OwnedShipments() - Returns a table with shipments owned buy the player

# Entity
ent:SetPlayerOwner(ply) - Makes the entity owned by a specific player (ply = Player to be owner)

ent:SetWorldOwner() - Makes the entity owned by the world

ent:SetSharedOwner()

ent:IsOwnable() - Returns if entity is ownable by a player

ent:IsDoor() - Returns if the entity is a door

ent:AllowedToOwn(ply) - Makes the entity possible to own by a specific player (ply = player able to own)

ent:GetDoorOwner() - Returns the owner of the door

ent:OwnedBy(ply)

ent:Owned() - Return true if the entity is owned


# MetaTable