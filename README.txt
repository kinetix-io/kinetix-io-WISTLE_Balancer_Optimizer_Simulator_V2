WISTLE - laptop demo (Release 2.4: model-wise manpower + Consolidated view)
=========================================================================

1. Unzip this folder anywhere (e.g. Desktop). Keep all files together.
2. Double-click START_WISTLE.bat (or open index.html in Chrome / Edge).
3. Log in with business unit AC -> INITIALIZE WISTLE.
4. Dashboard -> load the files from the sample_data folder:
     LG AC line : AC_Actual_Takt_Time_Data_Testing.csv + AC_GERP_Takt_Time_Master_Data.csv
     RAC sample : AC_TAKTDATA_Sample.csv + AC_MASTER_ST_Sample.csv
                  (+ AC_GMES_Plan_Sample.csv for the Predictive Planner / plan-weighted mix,
                     AC_Task_Precedence_Sample.csv for Line Design)
   then click REFRESH.

Works offline. No server or database is needed for: Dashboard, Optimizer
(model tabs, Consolidated tab, Auto-Optimize, Execute), Optimization Audit,
Predictive Planner, Line Design, Excel shuffle download/upload, User Guide.

Needs LG's server (not available on this laptop): saving/loading sessions,
Submit Overrides to the database, DB Dashboard, saved Precedence Master versions.
Messages about these in the browser console can be ignored during the demo.

Page md5: see MD5SUMS.txt
