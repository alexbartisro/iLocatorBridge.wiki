***
# Known Issues:
1. ~~pyiCloud has an issue with persisting cookies for the iCloud connection, so each time the script connects to iCloud, the user receives an email from Apple. iLocatorBridge uses some clever programming to connect only once, then persists the connection, so the user only receives the said email only when he/she starts iLocator.py~~ A fix has been merged into the pyiCloud library, no more emails!

2. WIP: if internet disconnects, iLocator does not detect it, and tries to connect to iCloud with an expired requester. Working on in!