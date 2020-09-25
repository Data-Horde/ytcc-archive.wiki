# Tutorial

## Getting Started

In order to run the worker you will need to provide "session cookies", you can think of this as a lazy way of logging onto YouTube:

- In a new/guest/Incognito browser profile, create a test Google account.
(Use a separate browser profile so the cookies don't get associated with your main Google account).
- **IMPORTANT: Set the default account language to English (United States). https://myaccount.google.com/language**
- **IMPORTANT: Visit YouTube.com. Set the YouTube site language (found by clicking on the profile image on the top right corner of youtube.com) to English (US).**
- Open developer tools and go to the Application tab in [Chrome](https://developers.google.com/web/tools/chrome-devtools/storage/cookies), or the Storage tab in [Firefox](https://developer.mozilla.org/en/Tools/Storage_Inspector).
Copy the full values for the following cookies on youtube.com: 
```HSID, SSID, and SID``` (note: don't miss the `.` at end of your `SID` entry).

The cookie values are needed because a Google account (any Google account) is required to access the community contributions editor, where much of the data is gathered from.

<p style="text-align:center;"><img class="centerImage" src="https://cdn.discordapp.com/attachments/755014597811109898/758618624902168586/unknown.png" width=80%></p>

- Last but not least you will need to pick a `TRACKER_USERNAME`, this is the name that is used for the [dashboard](https://tracker.archiveteam.org/ext-yt-communitycontribs/), think of it like your name on a leaderboard. 

**IMPORTANT: Keep your `TRACKER_USERNAME` alphanumeric and avoid spaces, to avoid getting errors.**

Now onto the question of Where to run the worker from...

## Method 1: Heroku

If you're familiar with Heroku, you can just deploy the YTCC archiving tool just by clicking here:

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/Data-Horde/ytcc-archive-heroku)

And if you're not familiar with Heroku, consider the following: 
- It's a cloud environment where you don't have to worry about bandwidth or turning off your computer.
- automatic updates every few hours. 
- Deploy up to 5 instances of it to a free Heroku account (total max monthly runtime 550 hours)
- no programming knowledge necessary, just create a new account and you'll be set!

Once you're registered or signed in, all you'll have to do is name your app whatever you want, and then fill in `HSID`, `SSID`, `SID` and the`TRACKER_USERNAME` of your choosing.
- The `TRACKER_USERNAME`
<p style="text-align:center;"><img class="centerImage" src="https://cdn.discordapp.com/attachments/755918971487911947/759049420809175050/H1.png" width=50%></p>
<p style="text-align:center;"><img class="centerImage" src="https://cdn.discordapp.com/attachments/755918971487911947/759049419206295583/H2.png" width=50%></p>

When setup completes, Heroku should continue to run the worker automatically until you cancel it.

You can deploy upto 5 copies of the same template (for free), if you want to maximize throughput! Just give the copies different app names.

## Method 2: Run Locally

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

- You'll have to specify your `HSID`, `SSID`, and `SID` inside of `config.json`
- The `TRACKER_USERNAME` can also be specified in `config.json` or as an environment variable.

## Method 3: Run in a Docker Container

Image on [dockerhub](https://hub.docker.com/r/fusl/ytcc-archive) provided by [Fusl](https://meo.ws).

```bash
docker pull fusl/ytcc-archive
```

Run a container with:

```bash
docker container run --restart=unless-stopped --network=host -d --tmpfs /grab/out --name=grab_ext-yt-communitycontribs -e HSID=[YOUR-HSID]-e SID=[YOUR-SID] -e SSID=[YOUR-SSID] -e TRACKER_USERNAME=[YOUR-TRACKER_USERNAME] -e PYTHONUNBUFFERED=1 fusl/ytcc-archive
```

**IMPORTANT: Take care to replace `[YOUR-HSID]`, `[YOUR-SID]`, `[YOUR-SSID]`, `[YOUR-TRACKER_USERNAME]` with your values.**

Feel free to `build` your own image using the Dockerfile provided in this repo.
