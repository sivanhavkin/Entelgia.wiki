<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width,initial-scale=1" />
    <title>How to Use This Repository — Entelgia</title>
    <style>
      :root{
        --bg:#0b0f19;
        --card:#121a2a;
        --text:#e8eefc;
        --muted:#b9c6e4;
        --accent:#7aa2ff;
        --accent2:#7dffcc;
        --border:rgba(255,255,255,.12);
        --shadow:0 10px 30px rgba(0,0,0,.35);
      }
      *{box-sizing:border-box}
      body{
        margin:0;
        font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, "Apple Color Emoji","Segoe UI Emoji";
        background: radial-gradient(1200px 700px at 20% 0%, rgba(122,162,255,.22), transparent 55%),
                    radial-gradient(1000px 600px at 80% 10%, rgba(125,255,204,.14), transparent 55%),
                    var(--bg);
        color:var(--text);
        line-height:1.55;
      }
      header{
        padding:40px 20px 10px;
        max-width: 980px;
        margin: 0 auto;
      }
      header h1{
        margin:0 0 10px;
        font-size: clamp(28px, 4vw, 40px);
        letter-spacing: .2px;
      }
      header p{
        margin:0;
        color:var(--muted);
        max-width: 70ch;
      }
      main{
        max-width: 980px;
        margin: 0 auto;
        padding: 20px;
        display: grid;
        grid-template-columns: 1.2fr .8fr;
        gap: 18px;
      }
      @media (max-width: 860px){
        main{ grid-template-columns: 1fr; }
      }
      section, aside{
        background: linear-gradient(180deg, rgba(255,255,255,.06), rgba(255,255,255,.03));
        border:1px solid var(--border);
        border-radius: 14px;
        box-shadow: var(--shadow);
        padding: 18px 18px 16px;
      }
      h2{
        margin:0 0 10px;
        font-size: 20px;
      }
      h3{
        margin:14px 0 8px;
        font-size: 16px;
        color: var(--text);
      }
      p{margin: 8px 0; color:var(--text)}
      .muted{color:var(--muted)}
      ul{
        margin: 8px 0 0 20px;
        padding:0;
      }
      li{margin: 6px 0; color:var(--text)}
      .callout{
        border-left: 4px solid var(--accent);
        padding: 10px 12px;
        background: rgba(122,162,255,.08);
        border-radius: 10px;
        margin-top: 10px;
      }
      .grid{
        display:grid;
        grid-template-columns: 1fr 1fr;
        gap: 12px;
        margin-top: 10px;
      }
      @media (max-width: 560px){
        .grid{grid-template-columns:1fr}
      }
      .card{
        border:1px solid var(--border);
        border-radius: 12px;
        padding: 12px;
        background: rgba(18,26,42,.55);
      }
      .card strong{
        color: var(--accent2);
        display:block;
        margin-bottom: 4px;
      }
      .steps ol{
        margin: 8px 0 0 20px;
        padding:0;
      }
      footer{
        max-width: 980px;
        margin: 0 auto;
        padding: 10px 20px 30px;
        color: var(--muted);
        font-size: 14px;
      }
      .meta{
        display:flex;
        gap:10px;
        flex-wrap:wrap;
        margin-top: 12px;
      }
      .pill{
        border:1px solid var(--border);
        background: rgba(255,255,255,.04);
        color: var(--muted);
        padding: 6px 10px;
        border-radius: 999px;
        font-size: 13px;
      }
      a{color: var(--accent); text-decoration: none}
      a:hover{text-decoration: underline}
    </style>
  </head>

  <body>
    <header>
      <h1>How to Use This Repository</h1>
      <p>
        Entelgia is <strong>not</strong> intended as a plug-and-play library. It is an experimental cognitive
        architecture designed to be studied, explored, and adapted.
      </p>
      <div class="meta" aria-label="Document metadata">
        <span class="pill">Last updated: March 2026</span>
        <span class="pill">Version: Entelgia 3.0.0</span>
      </div>
    </header>

    <main>
      <section aria-label="Usage guidance">
        <h2>What Entelgia Is (and Isn’t)</h2>
        <p>
          The repository should be viewed as a <strong>research platform</strong> and <strong>reference implementation</strong>,
          not as a finished framework.
        </p>

        <div class="callout">
          <p class="muted" style="margin:0;">
            You are encouraged to:
          </p>
          <ul>
            <li>extract ideas</li>
            <li>reinterpret components</li>
            <li>reshape the system to suit your own work</li>
          </ul>
        </div>

        <h2 style="margin-top:16px;">Recommended Ways to Use This Code</h2>
        <p class="muted">Entelgia can be useful in several ways:</p>

        <div class="grid" role="list" aria-label="Recommended approaches">
          <div class="card" role="listitem">
            <strong>Reference Architecture</strong>
            <div>Study the system as an example of persistent-state AI design.</div>
          </div>

          <div class="card" role="listitem">
            <strong>Design Patterns</strong>
            <div>Explore patterns for agent-based reasoning systems.</div>
          </div>

          <div class="card" role="listitem">
            <strong>Component Extraction</strong>
            <div>
              Reuse specific subsystems such as:
              <ul>
                <li>memory mechanisms</li>
                <li>dialogue loops</li>
                <li>agent control logic</li>
              </ul>
            </div>
          </div>

          <div class="card" role="listitem">
            <strong>Simplification &amp; Refactoring</strong>
            <div>Adapt and restructure subsystems to fit your own projects.</div>
          </div>

          <div class="card" role="listitem">
            <strong>Conceptual Inspiration</strong>
            <div>Treat the architecture as a conceptual sketch for alternative AI designs.</div>
          </div>

          <div class="card" role="listitem">
            <strong>Open to Reinterpretation</strong>
            <div>The codebase is intentionally open to reinterpretation.</div>
          </div>
        </div>

        <h2 style="margin-top:16px;">You Do Not Need to Use Everything</h2>
        <p>Entelgia is layered and exploratory by design. You can safely:</p>
        <ul>
          <li>ignore modules that are not relevant</li>
          <li>remove subsystems you do not need</li>
          <li>rename or reorganize classes</li>
          <li>keep a single concept and discard the rest</li>
        </ul>
        <p class="muted">
          The value of the repository lies in the ideas and structural patterns, not in adopting the entire codebase.
        </p>

        <h2 style="margin-top:16px;">Where to Start</h2>
        <p class="muted">
          If you are exploring the project for the first time, a practical path is:
        </p>
        <div class="steps">
          <ol>
            <li>Read the main agent loop to understand the system flow.</li>
            <li>Examine how memory and internal state are represented.</li>
            <li>Identify a single mechanism relevant to your needs.</li>
            <li>Extract or rewrite that component independently.</li>
          </ol>
        </div>
        <p class="muted">There is no single correct entry point.</p>

        <h2 style="margin-top:16px;">Experimental Nature — API Stability</h2>
        <p>Entelgia is an evolving research project. Because of this:</p>
        <ul>
          <li>class structures may change</li>
          <li>modules may be reorganized</li>
          <li>APIs may evolve between versions</li>
          <li>backward compatibility is not a priority</li>
        </ul>
        <p class="muted">
          If you depend on the code, treat it as a snapshot of an evolving architecture, not a stable external dependency.
        </p>

        <h2 style="margin-top:16px;">Contribution vs Adoption</h2>
        <p>Feedback, issues, and discussions are welcome.</p>
        <p class="muted">
          However, the project does not require collaboration to be useful. The primary goals of this repository are:
        </p>
        <ul>
          <li>exploration</li>
          <li>reinterpretation</li>
          <li>inspiration</li>
        </ul>
        <p class="muted">
          If parts of the system help you think differently or build something new, the project has fulfilled its purpose.
        </p>

        <h2 style="margin-top:16px;">Final Note</h2>
        <p><strong>Use what is useful.</strong></p>
        <p><strong>Change what does not fit.</strong></p>
        <p><strong>Let the rest go.</strong></p>
      </section>

      <aside aria-label="Summary sidebar">
        <h2>Quick Summary</h2>
        <p class="muted">
          Entelgia is best treated as a research codebase: learn from it, extract the parts you need, and adapt freely.
        </p>

        <h3>Good Fits</h3>
        <ul>
          <li>studying persistent agent state</li>
          <li>exploring multi-agent dialogue loops</li>
          <li>reusing memory + control subsystems</li>
          <li>building your own derivative architecture</li>
        </ul>

        <h3>Not a Good Fit</h3>
        <ul>
          <li>drop-in dependency with stable APIs</li>
          <li>guaranteed backwards compatibility</li>
          <li>production framework expectations</li>
        </ul>

        <div class="callout" style="border-left-color: var(--accent2); background: rgba(125,255,204,.08);">
          <p style="margin:0;">
            Treat this repository as a toolkit of ideas.
          </p>
        </div>
      </aside>
    </main>

    <footer>
      <div>
        Document: <strong>How to Use This Repository</strong> • Entelgia (v3.0.0) • March 2026
      </div>
    </footer>
  </body>
</html>