***
# Known Issues:
1. pyiCloud has an issue with persisting cookies for the iCloud connection, so each time the script connects to iCloud, the user receives an email from Apple. iLocatorBridge uses some clever programming to connect only once, then persists the connection, so the user only receives the said email only when he/she starts iLocator.py