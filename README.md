# chocobobutt
Chocobobutt Meters for FF14

## Log folder

**Connect log folder** points the board at IINACT's log folder. It reads the newest `.log` from the start and then every 2 s after that. Fights the meter missed get added to the fight history, marked "· log". Fights the meter did record get the log's per-skill breakdown merged in. Any players the meter left out (it sometimes sends only you) are added from the log, and the fight totals are recalculated to include them.

The rows for a fight that comes only from the log list the players who were in your party during that fight. It doesn't matter if your party changed afterwards or the folder was connected later. If a fight was saved with missing players by an older version, it rebuilds itself the next time the log is read.
