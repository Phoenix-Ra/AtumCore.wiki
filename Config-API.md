Here you will find the information how to take advantage of using the AtumCore configuration api


As you have probably already noticed the library has its own Config class, with more methods to use

## Basics
How to create new config file?

AtumAPI.getInstance().createLoadableConfig()


![image](https://github.com/Phoenix-Ra/AtumCore/assets/53151806/bbc2cd9b-49ae-4c32-8462-8041e324838b)

It is automatically added to the ConfigManager of the AtumPlugin instance.


How to save&reload configs?

Use ConfigManager

![image](https://github.com/Phoenix-Ra/AtumCore/assets/53151806/886d6426-fde7-4a42-bc7f-4fe68fe6ecab)



Hey! Where the Config#getConfigurationSection method?!

No worries, it has been renamed to a more meaningful name - getSubsection()


