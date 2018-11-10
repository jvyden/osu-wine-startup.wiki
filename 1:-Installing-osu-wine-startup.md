# Installing

## 1.1: osu! itself
You will want to either fix the updater for yourself, or grab a pre-installed osu install.

[A custom updater is planned](httpd://github.com/jvyden420/osu-wine-startup/issues/2), but it is not available currently.

The script assumes you have an osu! install at `~/osu/drive_c/osu`.

To make these folders, run `mkdir -p ~/osu/drive_c/osu`.

You can then move your install there.

## 1.2: The script

To start, you will want to clone this repo. You can do this using `git clone https://github.com/jvyden420/osu-wine-startup`

From there, you can change directory into the folder.

Then, you can simply run `cp osu /usr/local/bin/osu`.

After this, you need to create a file in your home folder called `.osu-config`. You can do this by running `touch ~/.osu-config`.

This is automatically run by the launcher every-time osu starts. You can leave this file completely blank, but it is recommended if you require commands to be run. If people want this, I can make it so it runs commands *after* osu is run.

You should be good now! run `osu`, and osu! should start.