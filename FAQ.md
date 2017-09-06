## How to make myself owner?
There are 2 ways to do this:
* Go in your server, register your account, login as rcon admin and do /cpanel.
* Go in your server, register your account, go to your database and edit the `Adminlevel` column in the `Players` table to 5

## How to create private vehicles?
This happens with the function `AddPrivateVehicle`. You can either call it in your gamemode (with `MV_cPanel/cPanel_Global` included) or with /privatevehicle command in-game.

An example I made in the bare gamemode:
```PAWN
//on top or wherever you declare your variables:
new pveh1, pveh2;

public OnGameModeInit()
{
	SetGameModeText("Bare Script");
	ShowPlayerMarkers(1);
	ShowNameTags(1);

	AddPlayerClass(265,1958.3783,1343.1572,15.3746,270.1425,0,0,0,0,-1,-1);

	pveh1 = AddStaticVehicle(411,2066.6536,1383.0491,10.3990,42.8399,64,1);
	pveh2 = AddStaticVehicle(411,2068.0728,1362.7678,10.3992,289.4241,64,1);

	AddPrivateVehicle(pveh1,"Michael@Belgium");
	AddPrivateVehicle(pveh2,"Whoever");
	return 1;
}
```

Thats it!