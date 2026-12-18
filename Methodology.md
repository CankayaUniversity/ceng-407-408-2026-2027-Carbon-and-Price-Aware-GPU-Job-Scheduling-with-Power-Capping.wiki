<html>
<body>
<!--StartFragment--><html><head></head><body><h1>CO₂RE – Methodology</h1>
<p>This page describes how the project's data are produced and how its experiments are run, so that every result on this wiki can be traced back to a procedure. Each dataset has its own page with the details; this page summarizes them and links to them instead of repeating them.</p>
<h2>1. Overview</h2>
<p>The project asks whether moving a deferrable GPU job in time and running it at a different GPU setting can lower its electricity cost and carbon emissions without missing its deadline (see <a href="https://claude.ai/chat/Research-Objectives-and-Hypotheses">Research Objectives and Hypotheses</a>). The method has four steps:</p>

Step | What is done | Result
-- | -- | --
1. Grid data | Hourly price and carbon intensity of Türkiye are built from EPİAŞ data | data/processed/hourly.parquet
2. GPU measurements | Real LLM jobs are run at several GPU settings while the wall power is measured | duration and energy per job and setting (job_profile.csv)
3. Estimation | Duration and energy are predicted from a job's token counts, or from a short benchmark of the job | job profiler, quick benchmark
4. Scheduling experiment | Strategies choose a start time and a GPU setting on every day of a past year and are scored with the actual hourly values | cost, carbon and deadline results per strategy


<p>O6 (real hardware) is tested in the spring semester: selected schedules are run on pc-1, and the predicted wall energy is compared with the measured wall energy run by run.</p>
<h2>8. Limits of the Method</h2>
<ul>
<li>Mostly one computer and one model; the second laptop runs a smaller model, so the two are not directly compared.</li>
<li>Three runs per setting; differences smaller than the run-to-run spread are not interpreted.</li>
<li>One job per day in the scheduling experiment; several jobs competing for the GPU are planned for the spring semester.</li>
<li>The price is the wholesale day-ahead price, and the carbon intensity is the average of generation in Türkiye, not the marginal emissions of an extra kWh.</li>
<li>The complaints are English texts about U.S. financial products, used as a stand-in for a bank's complaint workload.</li>
</ul>
<h2>Related</h2>
<ul>
<li><a href="https://claude.ai/chat/Research-Objectives-and-Hypotheses">Research Objectives and Hypotheses</a></li>
<li><a href="https://claude.ai/chat/Dataset-Description-and-Preprocessing">Dataset Description and Preprocessing</a>: <a href="https://claude.ai/chat/Grid-Data">Grid Data</a>, <a href="https://claude.ai/chat/Task-Data">Task Data</a>, <a href="https://claude.ai/chat/Measurement-Data">Measurement Data</a></li>
<li><a href="https://claude.ai/chat/Project-Plan">Project Plan</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html>