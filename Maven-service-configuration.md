**Maven**

To create .jar file for specific service zou are forced to use maven.

The easiest option is to go in Intellij IDEA:
- Open **'Run...'** tab
- Open **'Edit Configurations...'** option
- When window shows add via 'plus' button another configuration
- In **'Add New Configuration'** choose maven
- Set **'Working directory'** to service directory ex. F:/AnnouncementProcessor/announcement-processor-api
- Set **'Command line'** to: **clean install**

From now you can create jar files using this configuration.