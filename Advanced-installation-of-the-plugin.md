## Downloading the Plugin

To download the plugin, find the [latest release](https://github.com/elytrarush/TimingSystem/releases) and add the .jar file to your `/plugins` folder. If you were to start the server now, TimingSystem would not activate as you need to also [install the dependencies](#installing-dependencies).

## Installing Dependencies

TimingSystem has a few dependencies which are needed in order for TimingSystem to work. These are:

- [Paper server](https://papermc.io/) (_Spigot is not supported_)
- MYSQL/MariaDB database (_[installation steps](#adding-a-database) later in the guide_)
- [WorldEdit](https://dev.bukkit.org/projects/worldedit) **OR** [FastAsyncWorldEdit](https://www.spigotmc.org/resources/fastasyncworldedit.13932/) (FAWE RECOMMENDED)

### Optional Plugin

The following plugin is optional but recommended. TimingSystem utilises this for additional features.

- [DecentHolograms](https://www.spigotmc.org/resources/decentholograms-1-8-1-20-1-papi-support-no-dependencies.96927/)

## Adding a Database

Most Minecraft server hosts enable you to create a database for your server. The graphical design may be different per host, but the steps to create one are normally the same.

1. Locate where you can create a new database on your host, this is typically under a `Databases` tab.

![Database Tab](https://user-images.githubusercontent.com/45494209/197335550-aec85c3a-89f3-488f-98d1-948104a9412c.png)

2. Create a new database, the name of the database can be anything but it is recommended to name it 'timingsystem'

![Creating a Database](https://user-images.githubusercontent.com/45494209/197335576-ee19ec82-019c-4ef8-ad64-78beb5968574.png)

3. Locate the database you've just created on your server host. You are looking for the **host**, **port**, **database**, **username** and **password**. You'll need these in the next step, so note them down somewhere.

![Database Information](https://user-images.githubusercontent.com/45494209/197335809-31d616fe-2e98-4f7e-af5f-4470f51cdf8c.png)

4. After placing the .jar file in the `/plugins` folder, start the server to generate the `/plugins/TimingSystem` folder and the `config.yml` file. In this file, you must fill in the host, port, database, username and password according to the information provided by your server host, as shown in the image below:

![Editing the config file](https://user-images.githubusercontent.com/45494209/197335833-65ff25b5-6fa8-41bf-bab9-7660e01e6d23.png)

5. Restart the server. If all dependencies are installed and the database information is correct, then the plugin should work properly. If you need help installing the plugin fully, or are running into issues, be sure to contact [support](https://discord.boatlabs.net/) on the BoatLabs discord server.
