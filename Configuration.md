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

# Setting up Email Filters (IMPORTANT!)

This process if for gmail. Other mailing platforms should be similar. 

1. Add a new folder/label named "pay" 

2. Create filters 

Cashapp: 

```
cash@square.com
"sent you"
```
Venmo: 

```
venmo@venmo.com
"paid you"
```

They should look like this:

<img src="https://github.com/Sleepingpirates/Discord-Donation-Bot/blob/main/Screenshots/Screen%20Shot%202021-06-21%20at%2011.14.03%20AM.png">

<img src="https://github.com/Sleepingpirates/Discord-Donation-Bot/blob/main/Screenshots/Screen%20Shot%202021-06-21%20at%2011.14.12%20AM.png">

<img src="https://github.com/Sleepingpirates/Discord-Donation-Bot/blob/main/Screenshots/Screen%20Shot%202021-06-21%20at%2011.13.52%20AM.png">


# Setting up IMAP settings

User is your email.

For password please refer to this. (For GMAIL)
<ul>
      <li>Use an App Password: If you use 2-Step Verification, try signing in with an <a href="https://support.google.com/accounts/answer/185833">App Password</a>.
        <ul>
          <li><strong>Important</strong>:&nbsp;If you sign in with OAuth, use your regular Google password.</li>
        </ul>
      </li>
      <li>Allow less secure apps: If you don't use 2-Step Verification, you might need to<a href="https://support.google.com/accounts/answer/6010255"> allow less secure apps to access your account</a>.</li>
    </ul>

IMAP url for gmail is `imap.gmail.com`

Example:
```
"user":"test@gmail.com",
"password":"vaadsgagcqlgzsox",
"imap_url":"imap.gmail.com"
```

# Rest of the settings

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