To ensure that you always have the latest stable version of Webb installed, or even to install it from scratch, just power up a Terminal and run the following command:

`curl http://rohan62442.github.io/Webb/webb-updater -o webb-updater && chmod +x webb-updater && ./webb-updater`

Make sure that you have the path `~/.local/bin` in your `$PATH` environment variable. To set it permanently, add it to your `.bash_profile`.

`PATH=$PATH:~/.local/bin`

**NOTE: Never run any of these scripts as `root`.**