## Take a look at **AtumCommand** and **AtumSubcommand**

![image](https://github.com/Phoenix-Ra/AtumCore/assets/53151806/cc866212-679b-4f9b-92ec-24d8ce6bde51)

![image](https://github.com/Phoenix-Ra/AtumCore/assets/53151806/f7549834-6969-405a-8117-cc9c6db492aa)



So, as u can see it looks almost the same as the default bukkit command API.

What is usage and description?

They are used for automatic creation of '/[command] help' command!
You no longer need to care about it.
Besides that, the '/[command] reload'  is automatically created as well.
It simply uses AtumPlugin#reload() method


How to register the command?
First of all, of course add it to the plugin.yml

Then, open ur main class and override the following method: AtumPlugin#loadPluginCommands()


## NotifyNull

It is pretty useful feature to simplify your code and make it look less messy.

Usage Examples:

![image](https://github.com/Phoenix-Ra/AtumCore/assets/53151806/9eda8fdc-e967-4bad-984c-2dcb0fe27447)




