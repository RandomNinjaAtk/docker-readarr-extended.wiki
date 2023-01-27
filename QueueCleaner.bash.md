### Location
/config/extended/scripts/QueueCleaner.bash

### Schedule
Runs every 15 minutes

### Log File Location
/config/logs/QueueCleaner.txt (Viewable from within Readarr Web Interface, under "System" -> "Log Files")

### Purpose
Downloads that fail to auto-import by Readarr are considered to be stuck, the script will use Readarr's built in function to remove the stuck download from the queue and add it to the blocklist. This allows Readarr to perform a new search for the item.