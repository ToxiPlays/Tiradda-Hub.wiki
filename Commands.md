# General
`h>help` gives you information about the bot.\
returns HelpMessage\
`h>support` invites you to the Discord server where support is hosted.\
returns Invite\
`h>say <delete original message> <message>` will delete the invoking message if [delete original message] is "true", and will reply with [message]. Will respond with an error if the user is not an admin.\
returns Message
# Level Creation
`h>createlvl <difficulty>` creates a level with **Pending** status.\
returns LevelID\
`h>verify <LevelID>` plays the level if the command runner created it and it is in **Pending** status. If you beat the said level, the level is set to **Verified** status.\
returns PlayResults\
`h>upload <LevelID> <name>` checks if the level is in **Verified** status and the command runner created the level. If both conditions are met, the level becomes open for anyone to play, and the status of the said level is changed to **Uploaded**.\
returns PublicLevelID
# Level Playthrough
`h>play <PublicLevelID>` plays the level. If the specified level is **rated** and the command runner beats the level, the command runner gets stars. Otherwise, the command runner does not get stars.\
returns PlayResults\
`h>search <PublicLevelID>` searches the level database for the following level. If it is found, the bot will show info about who showed it.\
returns LevelInfo