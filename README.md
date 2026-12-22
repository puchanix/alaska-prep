# Alaska Prep

Heli-ski conditioning tracker for the March 13, 2027 Alaska trip. A single self-contained `index.html`: no build step, no dependencies. Installed to the iPhone home screen as a web app.

One session a day, 45 minutes at most. Alaska strength (Mon, Thu) alternates with back strength (Tue, Fri), with a descent simulation on Saturdays from week 3. Other days are easy days. The days are editable in **Plan**.

A daily check-in (leg pain, Aleve, leg gave way) drives one caution rule: rising pain suggests the easy routine, Aleve pauses increases, and the leg giving way stops training until a doctor clears it.

All data lives in the phone's browser storage under `alaskaprep.v1.*`. Use **Data → Save backup file** regularly.

Deployed by Vercel on every push to `main` (framework preset Other, no build command, no output directory).
