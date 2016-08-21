# Write a plugin to add a new backend

As of version 2.0 FeedReader is extendable via libpeas plugins to add new RSS-services.

Since FeedReader is divided in two processes, "feedreader-daemon" and "feedreader" (user interface), both of them need to be extended to add a new RSS-service.

Here is a list of things that need to be written:
* gsettings-schema
* UI-plugin
* UI-plugin metadata file
* daemon-plugin
* daemon-plugin metadata file
* CMakeLists.txt

## GSettings
If you have never heard of GSettings before take a look at [this page](https://developer.gnome.org/GSettings/) first.
The settings should be used to store all the login-information with the exception of passwords (use libsecret for them). So create a schema with all the keys needed for the service. This can include usernames, server-URLs, account-name, real name, access-keys and so on.

The gsettings-schema of the ttrss-plugin looks like [this](https://github.com/jangernert/FeedReader/blob/master/plugins/ttrss/org.gnome.feedreader.ttrss.gschema.xml).

## User interface plugin
The plugin for the user-interface will add the necessary widgets to gather all the login information. These are username, password, possible ht-access information or access-keys. A logo is technically not necessary, but is a nice touch that should be added.

First you need to add a new item to the drop-down-menu so the user can select the new option. The item is added to the "[m_listStore](https://github.com/jangernert/FeedReader/blob/master/plugins/demo/demoLoginWidget.vala#L22)" variable which is later on used to create the drop-down.

![](https://raw.githubusercontent.com/jangernert/FeedReader/gh-pages/images/wiki/ttrss_ui_liststore.png)

In addition to that the actual login-widgets should get packaged into a container widget and added as a new child to the "[m_stack](https://github.com/jangernert/FeedReader/blob/master/plugins/demo/demoLoginWidget.vala#L14)" variable with the same name as the plugin itself.

As an example, here is the login-widget of the ttrssUI-plugin inside the red borders:

![](https://raw.githubusercontent.com/jangernert/FeedReader/gh-pages/images/wiki/ttrss_ui_widgets.png)

For a more detailed description of all the methods take a look at the [demoLoginWidget](https://github.com/jangernert/FeedReader/blob/master/plugins/demo/demoLoginWidget.vala) of the demo-plugin.


## Daemon plugin

The job of the daemon-plugin is to gather all the content from the RSS-service and notify the UI after doing so.

All the different types of content are represented by a model-class
* [categories](https://github.com/jangernert/FeedReader/blob/master/src/Model/Category.vala)
* [feeds](https://github.com/jangernert/FeedReader/blob/master/src/Model/Feed.vala)
* [tags](https://github.com/jangernert/FeedReader/blob/master/src/Model/Tag.vala)
* [articles](https://github.com/jangernert/FeedReader/blob/master/src/Model/Article.vala)

For a more detailed description of all the methods take a look at the [demoInterface](https://github.com/jangernert/FeedReader/blob/master/plugins/demo/demoInterface.vala) of the demo-plugin.