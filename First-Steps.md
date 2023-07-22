## #1 Add AtumCore as a dependency

{version} replace with tag from the [releases](https://github.com/Phoenix-Ra/AtumCore/releases)
Use tag ending with '-old' for versions below **1.13**.

For versions **1.17+** use standard one

Gradle:
```
repositories {
     ...
     maven { url 'https://jitpack.io' }
}
dependencies { 
    compileOnly 'com.github.Phoenix-Ra:AtumCore:{version}'
}
```

Maven:
```
	<repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
	</repositories>
	
	<dependency>
	    <groupId>com.github.Phoenix-Ra</groupId>
	    <artifactId>AtumCore</artifactId>
	    <version>{version}</version>
	</dependency>
```

## #2 Create the main class

AtumCore has its own version of the JavaPlugin class from bukkit.

To be able to use all major lib features it has to be a parent of your main class.

![image](https://github.com/Phoenix-Ra/AtumCore/assets/53151806/37c300e5-c82c-418e-8cce-5348ee3fa6fa)

## #3 Add resources
The last step

In order for atum plugin to work properly,
 you need to add the **config.yml** and **lang.yml** files to the resources folder.

You can leave them empty.


Thats it! The only thing that is left is to add plugin.yml and then you can test it!


[More about AtumPlugin class](https://github.com/Phoenix-Ra/AtumCore/wiki/AtumPlugin-class-detailed)
