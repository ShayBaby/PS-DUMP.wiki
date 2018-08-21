# Under `twitch-tools` are some scripts in PS-DUMP. This explains basic usage.
***
### Check this page before filing bugs on `twitch-tools` scripts.

## These scripts require you have Streamlink installed and exacutable from the system PATH. Will ***not*** work without.
### Also, these scripts record in max quality. Please make sure you have the bandwidth for it. It will use up a lot.

`rec_twitch.ps1`

Open a shell (**WIN+R** enter _powershell_ and hit enter).

Enter C:\Users\.... into the shell filling the path to the folder you threw the script. Example:

***C:\Users\bgates\Downloads\rec-twitch.ps1***

If you have spaces:

***"C:\Users\Bill Gates\Downloads\rec-twitch.ps1"***

The script will start up. All you need to do is enter some details.

User: This is the streamers name on Twitch, like _RetroBecky_ for Twitch.tv/RetroBecky.

Recording Name: This is just what you want to name the file you want save. It should automatically record into an ****.mp4*** container in the folder you're in. So it will just be _name.mp4_ (you will get a message with the filename and directory after it completes).

Time: This is just an end time so it knows when to stop(). Pretty much. If you want it to end at 1:35PM, enter:

***1:35 PM***

Or 1:35AM?

***1:35 AM***

Easy. Have fun.

# TripodGG

### PLEASE DO NOT MESSAGE TRIPODGG ABOUT THIS SCRIPT.
### Join his discord and message @RetroBecky about it in the #tech-talk channel.
### TripodGG's discord: https://discord.gg/NWJS2tg

`specific/rec_tripodgg.ps1`

Same as above script, just more streamlined and only aimed at recording TripodGG's stream. Will not work elsewhere without modification. If he is not streaming it will record whoever he is hosting. Will save to _TripodGG-RANDOM_NAME.mp4_.