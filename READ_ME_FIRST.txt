H105 DETAILED PRECEDENCE OR-TOOLS BALANCER V44

What this app does:
- Reads the main-line Excel with subactivities.
- Treats every visible subactivity row as a task.
- Reads station total time rows as the source of truth and scales row times to match station totals.
- Infers parent activity/family names from activity text.
- Optional upload: parent precedence Excel with two columns:
    predecessor_activity, successor_activity
  If not uploaded, default broad process flow is used.
- Uses Google OR-Tools CP-SAT.
- Enforces:
    1. every subactivity assigned exactly once
    2. normal station-side load <= takt
    3. RH/LH separation
    4. internal subactivity order inside each parent activity
    5. pick/take/walk + next action same station
    6. parent activity precedence
    7. family closeness span constraints
    8. EOL fixed split as 2-worker capacity
- Downloads Excel in source-like RH/LH station-block format.

How to run:
1. Extract ZIP.
2. Double-click RUN_THIS_APP.bat.
3. Open http://localhost:8553 if browser does not open.
4. Upload your main-line Excel.
5. Optional: upload parent precedence Excel.
6. Select main-line sheet.
7. Enter line setting, base setting, base manpower, shift duration.
8. Click Balance Line.
9. Check:
    - normal over stations = 0
    - precedence validation = PASS
    - overall efficiency
10. Download balanced Excel.
