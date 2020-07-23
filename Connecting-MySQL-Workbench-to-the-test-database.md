# Connecting MySQL Workbench to the test database

## Instructions

1. Open MySQL Workbench.
1. Navigate to Database > Manage Connections... or click the wrench icon on the main page next to MySQL Connections.
[[images/getting-started/manage server connections.png]]
1. Click "New" in the bottom-left corner.
1. For "Connection Name", enter something that will help you remember what this database is, like "StarSpring UMTS test data".
1. Enter the connection parameters in the "Parameters" tab.
    1. For "Hostname", copy/paste `umts-test-data-do-user-1736919-0.a.db.ondigitalocean.com`.
    1. For "Port", enter 25060.
    1. For "Username", enter "viewonly".
    1. For "Password", click "Store in Vault ...". This will open a window which will prompt you for the password. In that window, copy/paste `ywfjpowknqm2gpv2`.
    1. For "Default Schema", enter "defaultdb".
1. Click "Test Connection". You should see a message indicating that the connection attempt was successful.  
[[images/getting-started/connection successful.png]]
1. Click "Close" to close the Manage Connections window.
1. You should now see a tile under "MySQL Connections" with the name you gave the connection. Click on it to open the workbench. 
[[images/getting-started/workbench tile.png]]