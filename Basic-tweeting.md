By and large, most people use `oysttyer` as an interactive client. In this mode, it acts much like a command line IRC or micq. Like such clients, **unless you specify otherwise, updates occur automatically and without any intervention from you**, although you can request an update early (see [[Built-in commands|Built-in-commands]]).

**To send a tweet, just type it**. Whatever doesn't appear to be a command (see [[Built-in commands|Built-in-commands]]) will be submitted and appear on the next update. Keep in mind that posting tweets and executing most commands are asynchronous operations, so don't expect instant feedback.

**If an update occurs and your tweet is overwritten on screen, don't worry: just hit CTRL-R**, and the line you're currently working on will be redisplayed. (If you have `-readline`, SPACE/BACKSPACE will usually do it; if you are using `-readline` and `Term::ReadLine::TTYtter`, your prompt should repaint itself automatically. See [`oysttyer` and `readline`]().)

**If you don't like the background updates, and only want updates to occur when you request them**, use the `-synch` option. In this mode, only tweets, or pressing RETURN/ENTER, cause updates to occur. This is useful for input methods like Kotoeri that may make it hard to refresh your current line, or if you simply don't like the effect, but robs you of automatic updates.

If you want to **cancel what you're typing** and start over, press **CTRL-U**.

If your tweet is over 140 characters, it will be automatically trimmed (hopefully intelligently to a word or punctuation boundary) and you will be offered a chance to accept or edit the trimmed version. This affects the [command history](). If you use the `-autosplit` option, you can let `oysttyer` break up long lines for you into multiple tweets (see [Command-line options]()). (NB: bytes != characters. See [`oysttyer` and UTF-8 support]() for why this matters.)

If your terminal supports ANSI colour sequences (or you force it on with `-ansi`), then replies to you appear in red, and your own tweets appear in yellow, by default.

If you want to pass coordinates for your current location and your account is already geo-enabled, look at [geolocation support]().

If tweets are too wide for your screen, you can wordwrap them with the -wrap option. This defaults to 79 characters, sufficient for most terminals and terminal programs.

If you keep fat-fingering your tweets, or are prone to cutting and pasting in the wrong window, or just want a second chance to approve stuff before it goes out to the Interwebs, you can force `oysttyer` to verify every tweet you (unintentionally or otherwise) type with the `-verify` option. A gentler option might even be `-slowpost`. For both of these (very useful: I couldn't live without `-slowpost`) options, again see [Command-line options]().

If `oysttyer` can't download any tweets or messages, or if the Twitter folks have put up an announcement or service outage page, `oysttyer` will report the error and retry automatically when it can. If your terminal supports ANSI colour sequences (or you force it on with `-ansi`), then server messages appear in magenta by default. 