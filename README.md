# Debate 3-Growth and Development Under Different Policy Regimes- Simulataion
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Economic Policy Regime Simulator</title>
  <style>
    :root {
      --bg-color: #0f172a;
      --card-bg: #1e293b;
      --accent-blue: #38bdf8;
      --accent-green: #4ade80;
      --accent-red: #f87171;
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
      --border-color: #334155;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    }

    body {
      background-color: var(--bg-color);
      color: var(--text-main);
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      padding: 20px;
    }

    .container {
      width: 100%;
      max-width: 950px;
      background: var(--card-bg);
      border-radius: 12px;
      padding: 24px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.5);
      border: 1px solid var(--border-color);
    }

    header {
      margin-bottom: 20px;
      border-bottom: 1px solid var(--border-color);
      padding-bottom: 12px;
    }

    h1 {
      font-size: 1.5rem;
      color: var(--accent-blue);
      margin-bottom: 4px;
    }

    p.subtitle {
      font-size: 0.875rem;
      color: var(--text-muted);
    }

    .grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 24px;
    }

    @media (max-width: 768px) {
      .grid {
        grid-template-columns: 1fr;
      }
    }

    .panel {
      background: rgba(15, 23, 42, 0.6);
      padding: 16px;
      border-radius: 8px;
      border: 1px solid var(--border-color);
    }

    .panel-title {
      font-size: 1rem;
      font-weight: 600;
      margin-bottom: 16px;
      color: var(--text-main);
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .control-group {
      margin-bottom: 16px;
    }

    .control-group label {
      display: flex;
      justify-content: space-between;
      font-size: 0.85rem;
      margin-bottom: 6px;
    }

    .slider-val {
      font-weight: bold;
      color: var(--accent-blue);
    }

    input[type=range] {
      width: 100%;
      accent-color: var(--accent-blue);
      cursor: pointer;
    }

    .preset-btns {
      display: flex;
      gap: 8px;
      margin-bottom: 16px;
    }

    .btn {
      flex: 1;
      padding: 8px 12px;
      font-size: 0.75rem;
      font-weight: 600;
      background: var(--border-color);
      color: var(--text-main);
      border: none;
      border-radius: 6px;
      cursor: pointer;
      transition: background 0.2s;
    }

    .btn:hover {
      background: #475569;
    }

    .btn.active {
      background: var(--accent-blue);
      color: #000;
    }

    .metric-card {
      background: var(--card-bg);
      padding: 12px;
      border-radius: 6px;
      margin-bottom: 12px;
      border: 1px solid var(--border-color);
    }

    .metric-header {
      display: flex;
      justify-content: space-between;
      font-size: 0.85rem;
      color: var(--text-muted);
      margin-bottom: 6px;
    }

    .metric-value {
      font-size: 1.25rem;
      font-weight: bold;
    }

    .bar-bg {
      height: 8px;
      background: var(--border-color);
      border-radius: 4px;
      overflow: hidden;
      margin-top: 6px;
    }

    .bar-fill {
      height: 100%;
      width: 0%;
      transition: width 0.3s ease, background-color 0.3s ease;
    }

    .status-badge {
      display: inline-block;
      padding: 2px 8px;
      border-radius: 12px;
      font-size: 0.75rem;
      font-weight: 600;
    }

    .status-good { background: rgba(74, 222, 128, 0.2); color: var(--accent-green); }
    .status-warn { background: rgba(248, 113, 113, 0.2); color: var(--accent-red); }
  </style>
</head>
<body>

<div class="container">
  <header>
    <h1>Economic Policy Regime Simulator</h1>
    <p class="subtitle">Interactive Macroeconomic Trade-off Model</p>
  </header>

  <div class="grid">
    <!-- Policy Controls -->
    <div class="panel">
      <div class="panel-title">🎛️ Policy Levers</div>
      
      <div class="preset-btns">
        <button class="btn" onclick="setPreset('inward')">1951–80 State-Led</button>
        <button class="btn" onclick="setPreset('probus')">1980–91 Pro-Biz</button>
        <button class="btn" onclick="setPreset('market')">1991+ Pro-Market</button>
      </div>

      <div class="control-group">
        <label>
          <span>State Planning & Heavy Industry</span>
          <span class="slider-val" id="stateVal">50%</span>
        </label>
        <input type="range" id="stateSlider" min="10" max="90" value="50" oninput="updateMetrics()">
      </div>

      <div class="control-group">
        <label>
          <span>Market Openness & FDI</span>
          <span class="slider-val" id="marketVal">50%</span>
        </label>
        <input type="range" id="marketSlider" min="10" max="90" value="50" oninput="updateMetrics()">
      </div>

      <div class="control-group">
        <label>
          <span>Social Safety Net & Subsidies</span>
          <span class="slider-val" id="welfareVal">50%</span>
        </label>
        <input type="range" id="welfareSlider" min="10" max="90" value="50" oninput="updateMetrics()">
      </div>
    </div>

    <!-- Output Gauges -->
    <div class="panel">
      <div class="panel-title">📊 Macroeconomic Performance</div>

      <!-- Metric 1: GDP Growth -->
      <div class="metric-card">
        <div class="metric-header">
          <span>Annual GDP Growth Rate</span>
          <span id="gdpStatus" class="status-badge status-good">Moderate</span>
        </div>
        <div class="metric-value" id="gdpVal">5.5%</div>
        <div class="bar-bg">
          <div class="bar-fill" id="gdpBar" style="background: var(--accent-blue);"></div>
        </div>
      </div>

      <!-- Metric 2: Gini Index -->
      <div class="metric-card">
        <div class="metric-header">
          <span>Wealth Inequality (Gini Index)</span>
          <span id="giniStatus" class="status-badge status-good">Balanced</span>
        </div>
        <div class="metric-value" id="giniVal">42.0</div>
        <div class="bar-bg">
          <div class="bar-fill" id="giniBar" style="background: var(--accent-green);"></div>
        </div>
      </div>

      <!-- Metric 3: Fiscal Stability -->
      <div class="metric-card">
        <div class="metric-header">
          <span>Fiscal Deficit Risk</span>
          <span id="fiscalStatus" class="status-badge status-good">Stable</span>
        </div>
        <div class="metric-value" id="fiscalVal">Moderate</div>
        <div class="bar-bg">
          <div class="bar-fill" id="fiscalBar" style="background: var(--accent-green);"></div>
        </div>
      </div>
    </div>
  </div>
</div>

<script>
  function updateMetrics() {
    const state = parseInt(document.getElementById('stateSlider').value);
    const market = parseInt(document.getElementById('marketSlider').value);
    const welfare = parseInt(document.getElementById('welfareSlider').value);

    document.getElementById('stateVal').innerText = state + '%';
    document.getElementById('marketVal').innerText = market + '%';
    document.getElementById('welfareVal').innerText = welfare + '%';

    // Calculate GDP Growth: Market openness drives growth heavily, state control dampens it if too high
    let gdp = 2.0 + (market * 0.08) - (state * 0.02) + (welfare * 0.01);
    gdp = Math.min(Math.max(gdp, 2.0), 9.5).toFixed(1);

    // Calculate Inequality (Gini): Market drives inequality up; welfare and state control pull it down
    let gini = 30.0 + (market * 0.35) - (welfare * 0.25) - (state * 0.1);
    gini = Math.min(Math.max(gini, 25.0), 65.0).toFixed(1);

    // Calculate Fiscal Deficit Risk: High state investment + welfare without market revenue creates risk
    let fiscalRisk = (state * 0.4) + (welfare * 0.5) - (market * 0.3);
    fiscalRisk = Math.min(Math.max(fiscalRisk, 10), 95);

    // Render GDP
    document.getElementById('gdpVal').innerText = gdp + '%';
    document.getElementById('gdpBar').style.width = (gdp / 10 * 100) + '%';
    const gdpBadge = document.getElementById('gdpStatus');
    if (gdp >= 6.5) { gdpBadge.innerText = 'High Growth'; gdpBadge.className = 'status-badge status-good'; }
    else if (gdp >= 4.0) { gdpBadge.innerText = 'Moderate'; gdpBadge.className = 'status-badge status-good'; }
    else { gdpBadge.innerText = 'Stagnant'; gdpBadge.className = 'status-badge status-warn'; }

    // Render Gini
    document.getElementById('giniVal').innerText = gini;
    document.getElementById('giniBar').style.width = (gini / 70 * 100) + '%';
    const giniBadge = document.getElementById('giniStatus');
    if (gini > 50) { 
      giniBadge.innerText = 'High Inequality'; 
      giniBadge.className = 'status-badge status-warn';
      document.getElementById('giniBar').style.background = 'var(--accent-red)';
    } else { 
      giniBadge.innerText = 'Balanced'; 
      giniBadge.className = 'status-badge status-good';
      document.getElementById('giniBar').style.background = 'var(--accent-green)';
    }

    // Render Fiscal Risk
    document.getElementById('fiscalBar').style.width = fiscalRisk + '%';
    const fiscalBadge = document.getElementById('fiscalStatus');
    const fiscalValText = document.getElementById('fiscalVal');
    if (fiscalRisk > 60) {
      fiscalValText.innerText = 'High Crisis Risk';
      fiscalBadge.innerText = 'Vulnerable';
      fiscalBadge.className = 'status-badge status-warn';
      document.getElementById('fiscalBar').style.background = 'var(--accent-red)';
    } else {
      fiscalValText.innerText = 'Stable Balance';
      fiscalBadge.innerText = 'Stable';
      fiscalBadge.className = 'status-badge status-good';
      document.getElementById('fiscalBar').style.background = 'var(--accent-green)';
    }
  }

  function setPreset(type) {
    if (type === 'inward') {
      document.getElementById('stateSlider').value = 80;
      document.getElementById('marketSlider').value = 20;
      document.getElementById('welfareSlider').value = 40;
    } else if (type === 'probus') {
      document.getElementById('stateSlider').value = 50;
      document.getElementById('marketSlider').value = 45;
      document.getElementById('welfareSlider').value = 75;
    } else if (type === 'market') {
      document.getElementById('stateSlider').value = 25;
      document.getElementById('marketSlider').value = 85;
      document.getElementById('welfareSlider').value = 45;
    }
    updateMetrics();
  }

  // Initial calculation
  updateMetrics();
</script>

</body>
</html>
