The normal Discord server usually has permissions setup by either experience or trial, error and guesswork. This is a guide dedicated to the topic of setting up an effective permission system.

## The recommended role order and structure (also works as a Getting Started section)

An example of a clean role structure.

Context: The following one assumes an Administrator as a Moderator and Core Administrator as a Manager. 8E and 8B are roles for an internal system and have no special permissions. Music Bots is a role to lock out certain bots from all channels. Bots is placed below staff members and has no special permissions. IveBot role has special permissions. The Member role has no special features and is used for a verification system.

![](https://u.teknik.io/tFqxY.png)

With a similar setup, here's how to implement your custom needs (open an issue at the issue tracker in case your need is not mentioned here).

1) Colour Roles

If you used the above setup and tips to get started, ensure you read Tips.

## Tips

### 1) Avoid giving bots their own roles unless they will administrate or manipulate server settings.

When you add a bot, think if the bot will be used for the purposes mentioned above. If not, it is recommended not to give it its own role. This can be done when adding the bot, by removing all permissions it asks for, which will prevent a role from being created, like this.

![](https://u.teknik.io/moJwX.png)

When a bot will do the above, only give it special permissions through its own role. For IveBot, the same is recommended.

### 2) Keep the staff roles minimal and controlled.

To prevent congestion, keep only two roles with staff permissions.

The first role, which can be Helper, Moderator or anything as such, can manage kicking members, manage roles, nicknames and some other little permissions, as well Manage Messages and all permissions from the voice section if you wish.

The second role, which can be Manager or Administrator has the administrator permission or, even better, all permissions excluding Mention Everyone or other permissions you wish. Administrators are practically invulnerable to all but higher staff members/the owner, and the Administrator permission in itself is very dangerous.

### 3) Keep bot roles higher than staff members if you know the bot handles permissions well.

You might not think of it but this enables the owner or other staff members which have the role position to do so to kick and ban other staff members. In case if any staff member causes trouble, which can happen if you have a staff application system, which is a bad idea, or a very new server. Either way, it helps.

IveBot is fully compliant with Discord's permission checks conducted.

### 4) Understand how the Muted role works.

The Muted role should be placed near the bottom of the role list. Why? Because the Muted role works like that. The Muted role isn't a role in which simply the permissions to send messages, add reactions and speak are not given. The Muted role is actually like any other role except the bot which created it sets up permission overrides in EVERY channel to prevent a person from doing those 3 actions. The former is actually ineffective in any case. The latter is effective. Hence, it is better to keep it near the bottom. Keeping it near the top may in fact interfere with administrative operations.

IveBot v3 onwards handles this for you. However, if you change the role position, then IveBot will not secure its position.

### 5) The height of a role is significant.

You absolutely CANNOT put roles in any order just to make them look better in the Members list. This opens up a whole new level of permission loopholes and is NOT recommended under any circumstances. Keep them in most permission to least permissions order.

### 6) Colour roles go above a Member's role. They should not go above a staff role.

This may enable certain staff members with certain privileges to have more leverage than others. In extreme cases, a Helper may even ban an Administrator. It is better to keep the colour roles if any above the Member role and make the Helper and Administrator roles colourless.

### 7) Create an alternate account to test each and every change you make.

Changing permissions can have a domino effect. It is better to test each permission instead of regretting later.

### 8) If you have a bot role, do not give it special permissions.

Avoid giving it any permission other than trivial ones members have. Staff members can use this as a loophole especially if the bot role is lower than staff roles.