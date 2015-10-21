Welcome to the stormhill_thecity wiki!

Intro:

This is a very rough and customized plugin for Hope in the City, a church in Austin, TX. ref: http://www.hopeinthecity.org .As such it will not work for your church without some modifications. If you know how to look through the code you will see what I mean. It mostly functions through shortcodes. It uses theCity Admin API to pull group information to list what we call Hope Groups. It uses the plaza API to pull events.

Initial Setup:

1. Add credentials for your church account. Go To /thecity_admin_api/ca-config.php and change "yourkeygoeshere" to your API key and "youtokengoeshere" to your api token

2. Go to /includes/events.php and change theCityUsername to whatever your user name on theCity Plaza happens to be.

That should get you started.