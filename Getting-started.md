<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Getting Started</h1>
<p><strong>What this page does:</strong> gets RootLens running on your computer and shows you the live dashboard.</p>
<h2>What you need</h2>
<ul>
<li>Windows with Docker Desktop (using WSL2)</li>
<li>Git</li>
<li>Python 3</li>
<li>VS Code and PowerShell</li>
</ul>
<h2>Concept first: what is <code>docker compose</code>?</h2>
<p>Each part of RootLens (the three services, the detector, Prometheus, Grafana) runs in its own container, which is like a tiny sealed computer. Docker Compose reads one file, <code>compose.yaml</code>, and starts them all together, already connected to each other.</p>
<h2>Step 1: get the code</h2>
<pre><code class="language-powershell">git clone https://github.com/HemashreeVI/RootLens.git
cd RootLens
</code></pre>
<h2>Step 2: start everything</h2>
<p>Start Docker Desktop first and wait until it says it is running. Then:</p>
<pre><code class="language-powershell">docker compose up -d
docker compose ps
</code></pre>
<p><strong>Expected:</strong> 6 containers listed as running (user-service, order-service, payment-service, detector, prometheus, grafana).</p>
<h2>Step 3: open the pages</h2>

What | URL
-- | --
Incident dashboard (refreshes every 5 s) | http://localhost:8002/dashboard
Prometheus | http://localhost:9090
Grafana ("RootLens Observability Dashboard") | http://localhost:3000
Order service health | http://localhost:8002/health


<p><strong>Expected:</strong> the dashboard loads and shows no open incidents.</p>
<h2>Daily workflow</h2>
<p>Use three terminals in the project folder.</p>
<ol>
<li>Start Docker Desktop, run <code>docker compose up -d</code>, then <code>docker compose ps</code>.</li>
<li><strong>Terminal 1:</strong> <code>docker compose logs -f detector</code> (watch what the detector decides).</li>
<li><strong>Terminal 2:</strong> <code>python .\traffic.py</code> (fake customers, about 5 requests per second, prints status counts every 5 s).</li>
<li><strong>Terminal 3:</strong> run your commands (break things, deploy, check endpoints).</li>
<li>After a test, reset, wait for <code>RESOLVE incident</code> in Terminal 1, then wait about a minute before the next test.</li>
</ol>
<h2>After you change code</h2>
<p>Rebuild only the service you changed:</p>
<pre><code class="language-powershell">docker compose up -d --build order-service
</code></pre>
<p>The Dockerfile copies files one by one. If you add a new file to a service, also add a <code>COPY</code> line for it, or the container will not see it.</p>
<h2>Saving your work</h2>
<pre><code class="language-powershell">git add .
git commit -m "Describe what you changed"
git push
</code></pre>
<p>Pushing triggers the CI checks automatically. See <a href="https://claude.ai/chat/Testing-and-CI">Testing and CI</a>.</p>
<h2>One rule to remember</h2>
<p>Never run <code>docker compose down -v</code>. The <code>-v</code> deletes the volume that holds your incident database. Use plain <code>docker compose down</code> if you need to stop things.</p></body></html><!--EndFragment-->
</body>
</html># Getting Started

**What this page does:** gets RootLens running on your computer and shows you the live dashboard.

## What you need

- Windows with Docker Desktop (using WSL2)
- Git
- Python 3
- VS Code and PowerShell

## Concept first: what is `docker compose`?

Each part of RootLens (the three services, the detector, Prometheus, Grafana) runs in its own container, which is like a tiny sealed computer. Docker Compose reads one file, `compose.yaml`, and starts them all together, already connected to each other.

## Step 1: get the code

```powershell
git clone https://github.com/HemashreeVI/RootLens.git
cd RootLens
```

## Step 2: start everything

Start Docker Desktop first and wait until it says it is running. Then:

```powershell
docker compose up -d
docker compose ps
```

**Expected:** 6 containers listed as running (user-service, order-service, payment-service, detector, prometheus, grafana).

## Step 3: open the pages

| What | URL |
|---|---|
| Incident dashboard (refreshes every 5 s) | http://localhost:8002/dashboard |
| Prometheus | http://localhost:9090 |
| Grafana ("RootLens Observability Dashboard") | http://localhost:3000 |
| Order service health | http://localhost:8002/health |

**Expected:** the dashboard loads and shows no open incidents.

## Daily workflow

Use three terminals in the project folder.

1. Start Docker Desktop, run `docker compose up -d`, then `docker compose ps`.
2. **Terminal 1:** `docker compose logs -f detector` (watch what the detector decides).
3. **Terminal 2:** `python .\traffic.py` (fake customers, about 5 requests per second, prints status counts every 5 s).
4. **Terminal 3:** run your commands (break things, deploy, check endpoints).
5. After a test, reset, wait for `RESOLVE incident` in Terminal 1, then wait about a minute before the next test.

## After you change code

Rebuild only the service you changed:

```powershell
docker compose up -d --build order-service
```

The Dockerfile copies files one by one. If you add a new file to a service, also add a `COPY` line for it, or the container will not see it.

## Saving your work

```powershell
git add .
git commit -m "Describe what you changed"
git push
```

Pushing triggers the CI checks automatically. See [[Testing and CI](https://claude.ai/chat/Testing-and-CI)](Testing-and-CI).

## One rule to remember

Never run `docker compose down -v`. The `-v` deletes the volume that holds your incident database. Use plain `docker compose down` if you need to stop things.