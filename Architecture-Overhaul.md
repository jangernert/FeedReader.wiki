This is a WIP draft of things floating around in my head...


# Motivation

FeedReader started out as "TTRSS-Reader" and was a simple GUI for reading articles from Tiny Tiny RSS. That was all I personally wanted from the application. No managing of feeds/articles, no different back-ends, no sharing services and so on. As time moved on, people asked for more features and wanted to use the application with different services. So without a clear goal what FeedReader should be, and what it should be able to do, the architecture always had to be adapted and modified. This lead to a couple of suboptimal decisions.

# The plan

Define what FeedReader should be, and most importantly what it should NOT be. I will try to list all difficulties I encountered during the development of FeedReader, so they can be discussed. And we can try to find the best solution for said problems.

My suggestion is to keep the UI as it is for now. And focus on rewriting the daemon. For bigger changes in the UI I would like to wait for Gtk+ 4 to mature and most importantly an [optimized version of the listbox](https://mail.gnome.org/archives/gtk-devel-list/2015-August/msg00051.html). Since I had to heavily work around performance issues with lots of rows in the article list and would like a cleaner solution the next time I touch that part of the code.

Rewriting the daemon and keeping the UI would mean keeping the concept of having 2 separate process that communicate via dbus. The dbus interface however could be slightly changed in the process. But more on that in the next section.

# The big picture

The big design decisions. Please feel free to discuss and make constructive suggestions. Also add a new topic if you feel like I missed something.

## Should we keep the daemon <-> UI approach in the long run?
Even with rewriting the daemon, the separate processes would be kept for now. But when the time comes to switch to Gtk+ 4 and possibly rewriting large parts of the UI code, I would like to integrate daemon and UI in one process and just destroy and create (or maybe even show and hide) the UI window.

1. The separate processes confuse new users. It makes it harder for them to debug their problems and provide useful information in bug reports. Basically the concept of the daemon has to be explained over and over again every few bug reports.

2. Updating FeedReader becomes non-trivial as different versions of daemon and UI _could_ be incompatible.

3. To add a new back-end to FeedReader, one has to currently write 2 different plugins. One for the UI bits and one for the actual back-end.

4. It complicates containerized package formats like Flatpak and Snap. This comes down to updating and debugging again, which in a container is even harder. And stuff like [this](https://github.com/flatpak/flatpak/issues/553)

## Sqlite?
This seems like a no-brainer to me. But are there any alternatives out there? Any benefits in using something like [libgdata](https://wiki.gnome.org/action/show/Projects/libgdata?action=show&redirect=libgdata) to stay flexible? I myself am quite happy with plain old Sqlite.

## Keep writing data to the database and notifying the UI about it?
Currently the UI can NOT modify or write new data to the database. It can only read data. The daemon gathers new data, writes it to the database and then notifies the UI to refresh specific things. So the daemon and the UI do not directly exchange data, but just notifications about what the other process should do.

This makes sense at least to me. On one hand d-bus is said to be quite slow with big amounts of data (never tested it though). On the other hand, the modified/new data might not be relevant to what the user is currently viewing the UI. It seems easier to let the UI figure out what data it needs to read from the database and then directly retrieve it.

Sqlite can handle multiple processes just fine as long as only one process is writing to it, which is the case with FeedReader ([Sqlite FAQ #5](https://sqlite.org/faq.html#q5)). Transactions are [atomic](https://sqlite.org/atomiccommit.html), which means it appears to clients as if all changes in a transaction happen at once.

Any suggestions here? I think the current approach is fine.

## Multiple back ends?
Should it be possible to have multiple back-ends active at the same time? Even multiple instances of the same back end? How should the data be organized. A separate database for each account? Settings stored dynamically just like we do for share services right now?
This would also enable the addition of instapaper and pocket as a back-end (we can just share links to them at the moment) alongside a "real" rss-service.

## Keep sharing in the UI?
Should we keep the logic of the share-feature in the UI process? Or does it make more sense for the daemon to handle it? In that case the UI would only send notifications to the daemon with what data to share and where to share it to. This would unfortunately also mean to split up the share plugins into a UI part and a back-end part as well as long as UI and back-end live in two different processes.

## Language
Currently FeedReader is written in vala (with some static linked C libraries). Vala has imo a nice syntax and is perfectly integrated in the gnome-stack. However, there are some pain points I had to overcome over the years. Once something goes wrong, vala is not very straight forward to debug. It is easy to produce memory leaks if you are not familiar with the internals of the language. And debugging such memory leaks involves reading through piles of ugly generated C code.

### Python
I myself are not familiar with Python, so I can't make any particular arguments for or against it. But since it is an interpreted language, it should be slower than native code. And I would have to learn the language first.

### C
I have some experience with C as well as using GObject via vala. But seeing GObject C code always scares me a little bit. It just seems like so much overhead and boilerplate code compared to the alternatives.

### Rust
Imo Rust seems like the way to go here. Rust and the gnome stack are not quite as integrated as vala yet. But I think it will get there. I have read the complete 2nd edition of `The Rust Programming Language` and am quite impressed. A lot of the concepts make a lot of sense. Until now I have just written small hello-world-style programs, trying to understand different aspects of the language. So I would have to get a little more familiar with it first. But I saw @brendanlong has some experience with it already. There are a ton of useful libraries (called "crates") available. Especially ones tailored to web/HTTP stuff.
Rust encourages writing unit tests early and checking external data for validity every step along the way. Invalid data caused lots of crashes in FeedReader. You can never just assume external data to be valid. I know that now =/. It also makes it very hard to produce corrupt memory or leaks unless you explicitly use advanced features of the language.
There are bindings for libcurl (alternative to libsoup), rss- and atom-parser, url-parsing library, sqlite-bindings, etc. So most of the stuff needed is already there.
However there are no bindings for libpeas, which would mean using a plugin system from the rust universe, if such a thing exists. Like I wrote earlier: The end goal is to have the UI and daemon merged into one process, unless someone convinces me otherwise. Unifying the plugins would mean using the same plugin system for the UI in case of a rewrite and integration in the same process. So this is something that has to be kept in mind here.

Feel free to discuss or suggest other languages.


# Problems in the current code

Here I will try to collect all the small problems and gotchas I encountered during development.

## Offline checks / daemon state
This should actually solvable without too much effort. Currently every startup of the UI and every sync a separate check if the server of the loaded back-end is still reachable is performed. This seems unnecessary. With proper error propagation syncing or marking an article as read could just be performed and depending on an error the daemon would be set in the appropriate state.
This would also mean thinking of the daemon as a stateful object from the beginning. Something like
- not configured
- online
- syncing
- offline
- vacuuming the db (aka spring cleaning)
Any objections?

## Caching user actions
There are two situations in which FeedReader tries to cache all the actions of the user. Only performing them locally now and on the server later. Or performing the whole action at a later point in time.
1. During Sync: When a sync starts, FeedReader queries a snapshot of the state of all articles (or the few hundred most recent) from the server. Mostly the un/read and un/starred attributes are from interest here. While the sync is ongoing, even if it only takes a few seconds, the user expects to be able to interact with already synced articles from past syncs. This can lead to the situation where the user clicked an article during an ongoing sync, marking it as read. But right as the sync ends, the state of the article gets overwritten with the queried state from the server marking it as unread again (FeedReader always assumes the server always holds the correct data). This means the reading and starring of articles during the sync should be cached and merged with the sync data before writing it to the database. Or write the cached data right after the sync if the time window was missed. Also perform the action on the server after the sync so it holds the updated state for the article as well. Every other action (like subscribing, renaming and so on) should be disabled during the sync.
2. When FeedReader is offline: This is a little more straight forward. When FeedReader is offline users should still be able to read articles and star them if they like. Everything else should be disabled in that state. In contrast to the caching during the sync, the actions have to be written to the harddrive somewhere (database?) as FeedReader could be offline over multiple application or pc restarts.

The biggest hurdle here is to reliably test the code. These 2 features were just slapped on top of the current implementation and have only been tested once.

## Different capabilities of back-ends
Every new back-end holds a new surprise, because it can or can't do something which every other back-end implemented before could or couldn't. Just to name a few examples:
- Multi-level-categories (only ttrss to my knowledge)
- Feeds can belong to multiple categories at the same time
- Doesn't support categories at all? (feedbin I think)
- Is the id of an feed tied to it's name (namechange->changed id)?
- Support for tags/labels
- Do initial sync (not necessary for local RSS)
- Sync categories, feeds and tags? (not necessary for local RSS)

One of the biggest pain-points is the fact that some API's don't respond with the generated id of created feeds/categories/tags. This means that FeedReader has to send the API call to create a feed and then do a complete sync afterwards for the feed to actually show up.

It would be nicer to have the id of the item after the first call and to temporarily create it locally ourselves (this would mean to have an RSS/Atom parser available to the whole daemon). I think in every case where the API doesn't tell us the generated id, there is a way to deterministically generate the id ourselves. Something like `user/user-id/category/category-name` and `feed/feed-url`.

All these differences should be abstracted nicely. Currently this is handled via methods in the plugin-interface: `bool supportFeatureX()` which simply returns a predefined value. I'm don't think this approach is wrong, just that it could be handled more nicely.

Also investigate what the capabilities of read-later services like pocket and instapaper are. I can imagine the API's to be somewhat different in contrast to RSS services. So there will be surprises in the case we want to support these as well.

## Different Sync-behavior
Similarly to the last item, syncing varies from back-end to back-end. The local back-end just needs to write new articles to the database and does not care about anything else. Every other back-end needs to also update the state of all other articles, since they could have been modified on another device or in the browser.
In addition to that ttrss for example syncs only so called "headlines". Headlines only contain id, title, and information about the state. But they don't contain the whole text or attachments. The headlines are used to sync up the status of already present articles in the database.  Every id that does not exist in the database (and is definitely a new article) can be used to request the full article afterwards. The queried new articles are then written to the database.

As you can see, the behavior can vary quite a bit. Still, the back-ends should ideally not have access to the database directly, but request every read/write via the plugin-interface. Vala/GObject can use signals in the plugin interface for that. I am sure other languages have similar features. So we need to figure out how to abstract this properly or provide a bunch of different methods for the back-ends to use.

### Suggestion:
Every plugin has two functions called something like `sync_gather_data()` and `sync_write_data()` which handle the complete sync. `sync_gather_data()` should first retrieve categories, feeds and tags.  This means the plugin can decide if syncing categories and feeds makes even sense (local). Then the function moves on to gather the articles. It does this however the API of the service requires to do this. All the gathered data is stored temporarily. As soon as `sync_gather_data()` returns, FeedReader calls `sync_write_data()`. Here the plugin can request to write the gathered data to the db however it sees fit. The plugin interface should provide all possible signals to do this (update field of article by ID, update article, write article, etc.) This would ensure near atomic behavior (writing the data without having to wait for anything else should be fast enough to not run into any issues here, right?) and thus avoid any possible issues with merging the data with the above mentioned cached actions during the sync.


## Handle string encoding from the very beginning
Nothing special. Just a reminder that this can get very annoying if only implemented as an afterthought. Check every incoming text for UTF-8 validity and convert html encoded characters like `&#246;` or `&ouml;` to it's UTF-8 representatives for every use outside of html-code (title and summaries).