# Tutorial

## Getting Started

In order to run these tools you will need to provide "session cookies", you can think of this as a lazy way of logging onto YouTube:

- In a new/guest/Incognito browser profile, create a test Google account.
(Use a separate browser profile so the cookies don't get associated with your main Google account).
- **IMPORTANT: Set the default account language to English (United States). https://myaccount.google.com/language**
- **IMPORTANT: Visit YouTube.com. Set the YouTube site language (found by clicking on the profile image on the top right corner of youtube.com) to English (US).**
- Open developer tools and go to the Application tab in [Chrome](https://developers.google.com/web/tools/chrome-devtools/storage/cookies), or the Storage tab in [Firefox](https://developer.mozilla.org/en/Tools/Storage_Inspector).
Copy the full values for the following cookies on youtube.com: 
```HSID, SSID, and SID``` (note: don't miss the `.` at end of your `SID` entry).

The cookie values are needed because a Google account (any Google account) is required to access the community contributions editor, where much of the data is gathered from.

<p style="text-align:center;"><img class="centerImage" src="https://cdn.discordapp.com/attachments/755014597811109898/758618624902168586/unknown.png" width=80%></p>

Last but not least you will need to pick a `TRACKER_USERNAME`, you can think of this as your name on the tracker leaderboard. Try to keep it alphanumeric and avoid spaces.

## Where to run the worker

Question....

## Heroku

If you're familiar with Heroku, you can just deploy the YTCC archiving tool just by clicking here:

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/Data-Horde/ytcc-archive-heroku)

And if you're not familiar with Heroku, consider the following: 
- automatic updates every few hours. 
- Deploy up to 5 instances of it to a free Heroku account (total max monthly runtime 550 hours)
- no programming knowledge necessary, just create a new account and you'll be set!

<p style="text-align:center;"><img class="centerImage" src="https://cdn.discordapp.com/attachments/755918971487911947/759049420809175050/H1.png" width=50%></p>
<p style="text-align:center;"><img class="centerImage" src="https://cdn.discordapp.com/attachments/755918971487911947/759049419206295583/H2.png" width=50%></p>

## Run locally

### Setup
- Ensure that the following are all installed on your system:
  - `python` 3.8.6, 
  - `zip`,
  - `curl`,
  - `rsync`

- Install the Python module requirements in the requirements.txt file 

```bash
pip install -r requirements.txt
# note that aioquic will be required for a future update.
```

- Because the captioning editor is only available to logged-in users, you will have to specify the values of three session cookies for any Google account (`HSID`, `SSID`, and `SID`).

The `TRACKER_USERNAME` can also be specified in `config.json` or as an environment variable. This is the name that is used for the [dashboard](https://tracker.archiveteam.org/ext-yt-communitycontribs/).


## Docker

WIP

You can also make a new image using the Dockerfile provided in this repo.

