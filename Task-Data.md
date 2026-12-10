<html>
<body>
<!--StartFragment--><html><head></head><body><h1>CO₂RE – Task Data</h1>
<h2>1. Overview</h2>
<p>The task data is the workload of the CO₂RE experiments: real customer complaints that a locally run language model classifies, summarizes or imitates. It represents the use case of the project, a bank's complaint team that processes the day's complaints overnight. The results are needed the next morning, not at once, so the job can be moved to cheaper and cleaner hours.</p>
<p>The files are produced by <code>test/shelly-plug-test/scripts/prepare_data.py</code> and stored in <code>test/shelly-plug-test/data/tasks/</code>. The same files are used in every clock sweep on both laptops, so energy and quality can be compared across GPU settings.</p>
<h2>2. Source</h2>
<p>All texts come from the <strong>CFPB Consumer Complaint Database</strong>, narratives archive (FOIA Electronic Reading Room).</p>

Item | Value
-- | --
Publisher | U.S. Consumer Financial Protection Bureau (CFPB)
Archive file | CCDB_Export_16_March_2026.zip (22 MB)
SHA-256 | 0d337dac973d1fdf874c1d9cd5909502bb29a71334543572f0b1aedcd5a58d24
Rows in the file | 614,945 complaints, 21,640 with a narrative
Language | English


<p>The outputs are deterministic on pc-1: in all three task sweeps, the outputs of every run at every GPU clock (19 runs per task, warm-up included) were identical to this reference (SHA-256 of all outputs, <code>results/&lt;task&gt;_output_check.csv</code>). Lowering the clock therefore changes time and energy, not the result.</p>
<h2>8. Assumptions and Limitations</h2>
<ul>
<li><strong>Label noise:</strong> the product label is chosen by the consumer, not by an expert, so some labels are wrong or ambiguous. The reachable accuracy is below 100%. The largest confusion is Debt collection vs Credit reporting: many debt-collection complaints are about the debt showing on a credit report.</li>
<li><strong>One source country:</strong> the complaints are about U.S. financial products. The project uses them as a realistic stand-in for a bank's complaint workload, not as Turkish banking data.</li>
<li><strong>English tokens:</strong> the same content in Turkish would probably need more tokens, so a Turkish job of the same size would take longer; this has not been measured.</li>
<li><strong>Fixed job size:</strong> each file is one job of fixed size. Larger or smaller jobs are estimated from per-token rates (see the job profiler).</li>
<li><strong>Output caps:</strong> 3 summaries are cut at 160 tokens, and the synthetic complaints are longer than the prompt asks. The caps and prompts are kept as they are so that all sweeps stay comparable.</li>
</ul>
<h2>9. How to Regenerate</h2>
<p>Download the archive ZIP (see Source), then from <code>test/shelly-plug-test/</code>:</p>
<pre><code class="language-bash">python scripts/prepare_data.py --zip CCDB_Export_16_March_2026.zip --out data/tasks
</code></pre>
<p>Compare the SHA-256 values in the new <code>manifest.json</code> with the committed one; they must match. How to run and evaluate the tasks is described in <code>test/shelly-plug-test/README.md</code> (<em>Running the tasks</em>).</p></body></html><!--EndFragment-->
</body>
</html>