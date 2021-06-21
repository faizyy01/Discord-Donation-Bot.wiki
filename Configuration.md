# Filling out settings in config.json

# Example config.json 

```
{
    "token": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
    "role": "donator",
    "Price": 10,
    "cashapp": "test",
    "venmo": "test",
    "note":"1a001-",
    "user":"test@gmail.com",
    "password":"vaadsgagcqlgzsox",
    "imap_url":"imap.gmail.com"
}
```

**Paste the discord bot token into "".** 

Example: "token": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",

Follow this [guide](https://discordpy.readthedocs.io/en/latest/discord.html) on how to get that. 
Note: When inviting the bot to your discord server make sure it has “Administrator” permission.

**Enable Intents.**

https://discordpy.readthedocs.io/en/latest/intents.html#privileged-intents

# Setting up Email (IMPORTANT!)


#Rest of the settings
**These settings can be configured from discord itself using the commands below.**

```
"role": "",
"Price": 10,
"cashapp": "",
"venmo": "",
```

```
.setprice <price>
This command is used to set/change price of donation. 
.setrole <@role>
This command is used to  set/change role of donation. 
.setpayment <cashapp/venmo> <address>
This command is used to  set/change address of payment method.
```