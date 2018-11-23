Welcome to the PCSocBot wiki!

# Dependencies
~~**Note: These aren't covered by `install.sh`, use your own package manager (e.g. `apt`) to get these.**~~

**`install.sh` is deprecated; refer to the Setup section.**

* `python3` with `pip3`, `python3-setuptools`, `python3-dev`
* `ffmpeg`
* `libffi-dev`

# Setup
~~Run `install.sh` to install required pip3 dependencies.~~

## Virtual Environment
I know your eyes are glazing over right now, but it's actually easier (and more important) than you think!

You can get virtual environments up and running in 3 easy steps:

### Get `venv`

If you have `python3`, you'll have the [venv](https://docs.python.org/3/library/venv.html) module already!

### Setup your virtual environment

Run `python3 -m venv env` in the root directory.

### Get in/out of your new virtual environment

To enter your shiny new virtual environment, run `source env/bin/activate`.
You'll know if you're in your virtual environment if you can see `(env)` above or before your prompt, like so:
```
$ source env/bin/activate
(env) $ 
```
To leave your virtual environment, run `deactivate`.

## Requirements
Run `pip3 install -r requirements.txt`. Make sure you're in your virtual environment!

And you're basically done! If you'd like to know more, I used [this article](https://realpython.com/python-virtual-environments-a-primer/) as a reference.

# Running
Run `bot.py` or `server.sh` for a keep-alive version that persists through crashes.

Currently, you'll need 3 API keys to actually run the bot: Discord (`export TOKEN=[YOUR KEY HERE]`), YouTube (`export YT_API=[YOUR KEY HERE]`), and Twitch (`export CLIENT_ID=[YOUR KEY HERE]`).

To get these, you'll need to:
* Discord: Go to [your developer dashboard](https://discordapp.com/developers) and make a new application with bot scopes. To invite it to your server, you can use the OAuth2 link generator (under the OAuth2 tab of your Application's dashboard) to generate a link to invite your bot.

* YouTube: [Follow these instructions](https://developers.google.com/youtube/v3/getting-started) and get your API Key.

* Twitch: Go to [your developer dashboard](https://glass.twitch.tv/console) and ask @Prant if you need further help because I didn't set it up ¯\\\_(ツ)\_/¯

If you're forking and you only want the core Discord stuff, you'll have to go and manually exclude the relevant files (`music.py`, `twich.py`) from `commands/__init__.py` and comment a line from `bot.py`. Yes, it's a pain in the neck, we're working on it.

# Contributing
You know the deal, open an issue or PR and we'll get to it eventually.

Code-base is very, *very* extensible thanks to Matt, just look in `commands` and see how things go. Notable good examples are `pingpong.py`, `mod.py` to start and `someone.py` for something more *spicy* 🔥.

[Read the discord.py docs](https://discordpy.readthedocs.io/en/latest/api.html)

Ping us in our [Discord](https://discord.gg/unswpcsoc) in #programming for hand-holding.