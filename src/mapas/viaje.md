---
layout: layouts/base.njk
title: Mapa de viaje – Everlund a Sundabar
---

<style>
  .map-container {
    width: 100%;
    overflow-x: scroll;
    -webkit-overflow-scrolling: touch;
    margin: 1.5rem 0;
    background: linear-gradient(to bottom, var(--paper), var(--paper-dark));
    border: 3px solid var(--accent-strong);
    border-image: linear-gradient(135deg, var(--gold-dim), var(--accent-strong), var(--gold-dim)) 1;
    box-shadow: var(--shadow-paper);
    padding: 1rem;
    position: relative;
  }
  #travel-map {
    display: block;
    min-width: 1400px;
    height: 540px;
    pointer-events: none;
  }
  .map-legend {
    display: flex;
    flex-wrap: wrap;
    gap: 1.2rem;
    justify-content: center;
    margin-top: 1rem;
    font-family: 'Crimson Text', serif;
    font-size: 0.95rem;
    color: var(--text-light);
  }
  .map-legend-item {
    display: flex;
    align-items: center;
    gap: 0.4rem;
  }
  .legend-swatch {
    width: 18px;
    height: 18px;
    border-radius: 3px;
    border: 1px solid var(--border);
  }
  .map-title {
    font-family: 'Cinzel Decorative', serif;
    font-weight: 700;
    font-size: 1.5rem;
    text-align: center;
    color: var(--accent-strong);
    margin-bottom: 0.5rem;
  }
  .map-subtitle {
    font-family: 'Crimson Text', serif;
    font-style: italic;
    text-align: center;
    color: var(--muted);
    margin-bottom: 1rem;
    font-size: 0.95rem;
  }
  .map-tooltip {
    position: absolute;
    background: var(--paper);
    border: 2px solid var(--gold-dim);
    padding: 0.5rem 0.8rem;
    font-family: 'Crimson Text', serif;
    font-size: 0.9rem;
    color: var(--text);
    pointer-events: none;
    opacity: 0;
    transition: opacity 0.15s;
    z-index: 10;
    white-space: nowrap;
    box-shadow: 0 4px 12px rgba(0,0,0,0.4);
  }
  .map-tooltip.has-desc {
    white-space: normal;
    max-width: 320px;
  }
  .map-tooltip .tooltip-desc {
    display: block;
    margin-top: 0.4rem;
    font-style: italic;
    font-size: 0.85rem;
    color: var(--text-light);
    line-height: 1.4;
  }
  .map-tooltip.visible { opacity: 1; }
  .player-pulse {
    animation: player-glow 2s ease-in-out infinite;
  }
  @keyframes player-glow {
    0%, 100% { opacity: 0.3; }
    50% { opacity: 1; }
  }
</style>

<div class="scroll">
  <h1 class="map-title">Ruta de Marcha</h1>
  <p class="map-subtitle">De Everlund a Sundabar — Campaña 1484 CdD</p>

  <div class="map-container" id="map-wrapper">
    <svg id="travel-map" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1400 540"></svg>
    <div class="map-tooltip" id="map-tooltip"></div>
  </div>

  <div class="map-legend">
    <span class="map-legend-item"><span class="legend-swatch" style="background:#3a6b45;"></span> Bosque — 12h/casilla</span>
    <span class="map-legend-item"><span class="legend-swatch" style="background:#6b5542;"></span> Montaña — 12h/casilla</span>
    <span class="map-legend-item"><span class="legend-swatch" style="background:#2a5a7a;"></span> Río — 8h/casilla</span>
    <span class="map-legend-item"><span class="legend-swatch" style="background:#7a6040;"></span> Carretera — 6h/casilla</span>
    <span class="map-legend-item"><span class="legend-swatch" style="background:#8b1a1a;"></span> Ciudad</span>
  </div>
</div>

<script type="module">
import rough from 'https://cdn.jsdelivr.net/npm/roughjs@4.6.6/+esm';

const mapData = {{ travel_map | dump | safe }};
const svg = document.getElementById('travel-map');
const rc = rough.svg(svg);
const tooltip = document.getElementById('map-tooltip');
const wrapper = document.getElementById('map-wrapper');
const nodes = mapData.nodes;
const edges = mapData.edges;

const COLORS = {
  forest:   { stroke: '#1a3a20', bg: 'rgba(232,220,200,0.85)' },
  mountain: { stroke: '#5a4a3a', bg: 'rgba(107,85,66,0.25)' },
  river:    { stroke: '#1e4a66', bg: 'rgba(42,90,122,0.3)' },
  road:     { stroke: '#6b5030', bg: 'rgba(122,96,64,0.25)' },
  city:     { stroke: '#5a0f0f', bg: 'rgba(139,26,26,0.3)' }
};
const TERRAIN_NAMES = { forest:'Bosque', mountain:'Montaña', river:'Río', road:'Carretera', city:'Ciudad' };
const TERRAIN_HOURS = { forest:'12h', mountain:'12h', river:'8h', road:'6h', city:'—' };

// ═══════════════════════════════════════
// LAYER 0: Terrain zone washes
// ═══════════════════════════════════════

// Mountain zone wash (full width)
svg.appendChild(rc.rectangle(80, 0, 1320, 150, {
  fill: 'rgba(107,85,66,0.05)', fillStyle: 'solid',
  stroke: 'none', roughness: 3
}));

// Forest zone wash
svg.appendChild(rc.rectangle(100, 130, 1000, 110, {
  fill: 'rgba(58,107,69,0.04)', fillStyle: 'solid',
  stroke: 'none', roughness: 3
}));

// River zone wash
svg.appendChild(rc.rectangle(50, 260, 1100, 90, {
  fill: 'rgba(42,90,122,0.04)', fillStyle: 'solid',
  stroke: 'none', roughness: 3
}));

// ═══════════════════════════════════════
// LAYER 1: Mountain range
// ═══════════════════════════════════════

const peaks = [
  // Left range (above forest, distant/smaller)
  [100,110,28,38], [145,80,24,35], [185,100,26,32],
  [230,70,30,42], [275,95,25,35], [320,75,28,40],
  [365,105,24,32], [410,65,30,45], [455,90,26,38],
  [500,72,28,42], [545,100,24,34], [590,80,26,38],
  // Right range (bigger, more dramatic)
  [630,110,40,55], [670,50,38,65], [720,95,40,52],
  [770,30,44,70], [825,80,38,58], [875,20,46,75],
  [935,65,40,60], [985,15,42,68], [1045,55,38,58],
  [1095,25,44,65], [1145,70,38,52], [1190,35,40,60],
  [1240,75,36,50], [1285,40,42,58], [1330,80,38,48]
];
peaks.forEach(([px, py, w, h]) => {
  svg.appendChild(rc.polygon([
    [px, py], [px - w, py + h], [px + w, py + h]
  ], {
    fill: 'rgba(107,85,66,0.18)', fillStyle: 'hachure',
    fillWeight: 0.6, hachureGap: 4,
    stroke: 'rgba(90,70,50,0.35)', strokeWidth: 1.5, roughness: 2
  }));
});
// Snow on odd peaks
peaks.filter((_, i) => i % 2 === 1).forEach(([px, py]) => {
  svg.appendChild(rc.polygon([
    [px, py], [px - 12, py + 18], [px + 12, py + 18]
  ], {
    fill: 'rgba(255,255,255,0.5)', fillStyle: 'solid',
    stroke: 'rgba(180,180,195,0.35)', strokeWidth: 0.8, roughness: 1.5
  }));
});

// ═══════════════════════════════════════
// LAYER 2: River course
// ═══════════════════════════════════════

const riverPts = [
  [10,340], [80,338], [140,335], [230,328], [320,322],
  [410,318], [500,312], [590,308], [680,302], [770,298],
  [860,292], [950,288], [1060,278], [1180,260], [1340,230], [1400,220]
];

// Wide water body
for (let off = -25; off <= 25; off += 5) {
  const opacity = 0.12 - Math.abs(off) * 0.003;
  const pts = riverPts.map(([x, y]) => [x, y + off + (Math.random()-0.5)*3]);
  for (let i = 0; i < pts.length - 1; i++) {
    svg.appendChild(rc.line(pts[i][0], pts[i][1], pts[i+1][0], pts[i+1][1], {
      stroke: `rgba(42,90,122,${opacity})`, strokeWidth: 3, roughness: 2.5
    }));
  }
}
// Central strong flow
for (let i = 0; i < riverPts.length - 1; i++) {
  svg.appendChild(rc.line(riverPts[i][0], riverPts[i][1], riverPts[i+1][0], riverPts[i+1][1], {
    stroke: 'rgba(42,90,122,0.35)', strokeWidth: 4, roughness: 1.8
  }));
}
// Ripple marks
for (let i = 2; i < riverPts.length - 2; i += 2) {
  const [rx, ry] = riverPts[i];
  svg.appendChild(rc.arc(rx, ry, 12, 6, 0, Math.PI, false, {
    stroke: 'rgba(42,90,122,0.2)', strokeWidth: 1, roughness: 2
  }));
}

// ═══════════════════════════════════════
// LAYER 3: Road
// ═══════════════════════════════════════

const roadPts = [
  [30,445], [140,448], [240,445], [340,440], [440,435],
  [540,430], [640,425], [740,420], [840,415], [940,410],
  [1060,400], [1200,360], [1340,230]
];
// Wide dusty path
for (let i = 0; i < roadPts.length - 1; i++) {
  svg.appendChild(rc.line(roadPts[i][0], roadPts[i][1], roadPts[i+1][0], roadPts[i+1][1], {
    stroke: 'rgba(122,96,64,0.12)', strokeWidth: 24, roughness: 3
  }));
}
// Center line
for (let i = 0; i < roadPts.length - 1; i++) {
  svg.appendChild(rc.line(roadPts[i][0], roadPts[i][1], roadPts[i+1][0], roadPts[i+1][1], {
    stroke: 'rgba(122,96,64,0.25)', strokeWidth: 6, roughness: 2
  }));
}
// Dashes
for (let i = 0; i < roadPts.length - 1; i++) {
  svg.appendChild(rc.line(roadPts[i][0], roadPts[i][1], roadPts[i+1][0], roadPts[i+1][1], {
    stroke: 'rgba(122,96,64,0.4)', strokeWidth: 1.5,
    roughness: 1.5, strokeLineDash: [8, 10]
  }));
}

// ═══════════════════════════════════════
// LAYER 4: Trees
// ═══════════════════════════════════════

function drawTree(x, y, s) {
  // Trunk
  svg.appendChild(rc.line(x, y, x, y - s * 0.35, {
    stroke: 'rgba(70,45,20,0.6)', strokeWidth: 2, roughness: 0.8
  }));
  // Lower canopy
  svg.appendChild(rc.polygon([
    [x, y - s * 1.1], [x - s * 0.55, y - s * 0.25], [x + s * 0.55, y - s * 0.25]
  ], {
    fill: 'rgba(50,95,55,0.5)', fillStyle: 'hachure',
    fillWeight: 0.6, hachureGap: 3,
    stroke: 'rgba(35,75,40,0.6)', strokeWidth: 1, roughness: 2
  }));
  // Upper canopy
  svg.appendChild(rc.polygon([
    [x, y - s * 1.4], [x - s * 0.4, y - s * 0.65], [x + s * 0.4, y - s * 0.65]
  ], {
    fill: 'rgba(45,85,50,0.45)', fillStyle: 'hachure',
    fillWeight: 0.5, hachureGap: 3,
    stroke: 'rgba(35,75,40,0.5)', strokeWidth: 0.8, roughness: 2
  }));
}

const treePosns = [
  // Dense forest band
  [120,240],[155,225],[195,250],[215,215],[250,240],[275,210],
  [300,248],[330,205],[365,235],[395,220],[425,245],[455,208],
  [485,240],[520,215],[545,245],[575,208],[605,235],[635,215],
  [665,245],[695,210],[730,240],[755,208],[795,240],[825,215],
  [855,238],[885,210],[915,240],[945,215],[975,235],[1005,215],
  [1035,240],[1060,215],
  // Extra scattered
  [135,260],[245,260],[370,255],[500,255],[620,250],[750,255],
  [880,250],[1010,250],
  // South of river (sparse)
  [1110,360],[1155,385],[1200,350],[1250,375],[1290,355],[1340,385],
  // Southeast (between road and river, toward Sundabar)
  [1080,340],[1120,395],[1170,355],[1220,390],[1260,340],
  [1300,370],[1330,350],[1100,420],[1160,440],[1220,430],
  [1280,415],[1330,430],[1080,460],[1150,470],[1230,460],
  // West flank
  [75,285],[90,260],[55,300]
];
treePosns.forEach(([tx, ty]) => {
  drawTree(tx + (Math.random()-0.5)*8, ty + (Math.random()-0.5)*6, 18 + Math.random()*10);
});

// ═══════════════════════════════════════
// LAYER 5: Castles
// ═══════════════════════════════════════

function drawCastle(cx, cy, s) {
  // Base wall
  svg.appendChild(rc.rectangle(cx - s, cy - s*0.5, s*2, s, {
    fill: 'rgba(120,90,60,0.25)', fillStyle: 'cross-hatch',
    fillWeight: 0.6, hachureGap: 3,
    stroke: 'rgba(90,60,30,0.7)', strokeWidth: 2, roughness: 1.5
  }));
  // Left tower
  svg.appendChild(rc.rectangle(cx - s*1.2, cy - s*1.4, s*0.55, s*1.9, {
    fill: 'rgba(120,90,60,0.2)', fillStyle: 'cross-hatch',
    fillWeight: 0.4, hachureGap: 3,
    stroke: 'rgba(90,60,30,0.65)', strokeWidth: 1.8, roughness: 1.5
  }));
  // Right tower
  svg.appendChild(rc.rectangle(cx + s*0.65, cy - s*1.4, s*0.55, s*1.9, {
    fill: 'rgba(120,90,60,0.2)', fillStyle: 'cross-hatch',
    fillWeight: 0.4, hachureGap: 3,
    stroke: 'rgba(90,60,30,0.65)', strokeWidth: 1.8, roughness: 1.5
  }));
  // Left tower cap
  svg.appendChild(rc.polygon([
    [cx - s*0.92, cy - s*1.7],
    [cx - s*1.3, cy - s*1.35],
    [cx - s*0.55, cy - s*1.35]
  ], {
    fill: 'rgba(139,26,26,0.35)', fillStyle: 'solid',
    stroke: 'rgba(90,60,30,0.6)', strokeWidth: 1.5, roughness: 1.5
  }));
  // Right tower cap
  svg.appendChild(rc.polygon([
    [cx + s*0.92, cy - s*1.7],
    [cx + s*0.55, cy - s*1.35],
    [cx + s*1.3, cy - s*1.35]
  ], {
    fill: 'rgba(139,26,26,0.35)', fillStyle: 'solid',
    stroke: 'rgba(90,60,30,0.6)', strokeWidth: 1.5, roughness: 1.5
  }));
  // Center tower (taller)
  svg.appendChild(rc.rectangle(cx - s*0.25, cy - s*1.6, s*0.5, s*1.1, {
    fill: 'rgba(120,90,60,0.2)', fillStyle: 'cross-hatch',
    fillWeight: 0.4, hachureGap: 3,
    stroke: 'rgba(90,60,30,0.6)', strokeWidth: 1.5, roughness: 1.5
  }));
  // Center tower cap
  svg.appendChild(rc.polygon([
    [cx, cy - s*2],
    [cx - s*0.35, cy - s*1.55],
    [cx + s*0.35, cy - s*1.55]
  ], {
    fill: 'rgba(139,26,26,0.4)', fillStyle: 'solid',
    stroke: 'rgba(90,60,30,0.6)', strokeWidth: 1.2, roughness: 1.5
  }));
  // Gate arch
  svg.appendChild(rc.arc(cx, cy + s*0.5, s*0.6, s*0.7, Math.PI, 2*Math.PI, true, {
    fill: 'rgba(30,20,10,0.3)', fillStyle: 'solid',
    stroke: 'rgba(90,60,30,0.5)', strokeWidth: 1.5, roughness: 1
  }));
  // Battlements (top of wall)
  for (let bx = cx - s*0.8; bx <= cx + s*0.8; bx += s*0.3) {
    svg.appendChild(rc.rectangle(bx - s*0.08, cy - s*0.7, s*0.16, s*0.2, {
      fill: 'rgba(120,90,60,0.3)', fillStyle: 'solid',
      stroke: 'rgba(90,60,30,0.5)', strokeWidth: 1, roughness: 1.5
    }));
  }
}

drawCastle(60, 310, 28);
drawCastle(1340, 210, 32);

// Town icons for Hilltop & Lhuvenhead
function drawTown(cx, cy) {
  // Main building
  svg.appendChild(rc.rectangle(cx - 12, cy - 8, 24, 18, {
    fill: 'rgba(120,90,60,0.25)', fillStyle: 'cross-hatch',
    fillWeight: 0.5, hachureGap: 3,
    stroke: 'rgba(90,60,30,0.6)', strokeWidth: 1.5, roughness: 1.5
  }));
  // Roof
  svg.appendChild(rc.polygon([
    [cx, cy - 20], [cx - 15, cy - 8], [cx + 15, cy - 8]
  ], {
    fill: 'rgba(139,26,26,0.3)', fillStyle: 'solid',
    stroke: 'rgba(90,60,30,0.5)', strokeWidth: 1.2, roughness: 1.5
  }));
  // Side house
  svg.appendChild(rc.rectangle(cx + 14, cy - 3, 12, 13, {
    fill: 'rgba(120,90,60,0.2)', fillStyle: 'solid',
    stroke: 'rgba(90,60,30,0.45)', strokeWidth: 1, roughness: 1.5
  }));
  svg.appendChild(rc.polygon([
    [cx + 20, cy - 10], [cx + 13, cy - 3], [cx + 27, cy - 3]
  ], {
    fill: 'rgba(139,26,26,0.25)', fillStyle: 'solid',
    stroke: 'rgba(90,60,30,0.4)', strokeWidth: 0.8, roughness: 1.5
  }));
}

drawTown(740, 108);
drawTown(440, 423);

// ═══════════════════════════════════════
// LAYER 6: Route labels
// ═══════════════════════════════════════

[
  { text:'BOSQUE', x:400, y:160, c:'rgba(35,75,40,0.3)' },
  { text:'MONTAÑA', x:940, y:52, c:'rgba(90,70,50,0.3)' },
  { text:'RÍO SUNDABAR', x:580, y:365, c:'rgba(30,70,100,0.25)' },
  { text:'CARRETERA', x:580, y:485, c:'rgba(100,75,45,0.25)' }
].forEach(rl => {
  const t = document.createElementNS('http://www.w3.org/2000/svg', 'text');
  t.setAttribute('x', rl.x);
  t.setAttribute('y', rl.y);
  t.setAttribute('text-anchor', 'middle');
  t.setAttribute('font-family', "'Cinzel Decorative', serif");
  t.setAttribute('font-size', '26');
  t.setAttribute('font-weight', '700');
  t.setAttribute('fill', rl.c);
  t.setAttribute('letter-spacing', '10');
  t.textContent = rl.text;
  svg.appendChild(t);
});

// ═══════════════════════════════════════
// LAYER 7: Edges
// ═══════════════════════════════════════

edges.forEach(e => {
  const a = nodes[e.from], b = nodes[e.to];
  if (!a || !b) return;
  svg.appendChild(rc.line(a.x, a.y, b.x, b.y, {
    stroke: e.cross ? 'rgba(139,26,26,0.3)' : 'rgba(70,50,30,0.45)',
    strokeWidth: e.cross ? 1.2 : 2,
    roughness: 1.4,
    strokeLineDash: e.cross ? [5, 4] : undefined
  }));
});

// ═══════════════════════════════════════
// LAYER 7b: Visited path (footprints)
// ═══════════════════════════════════════

if (mapData.visitedPath && mapData.visitedPath.length > 1) {
  const path = mapData.visitedPath.map(id => nodes[id]).filter(Boolean);
  for (let i = 0; i < path.length - 1; i++) {
    const a = path[i], b = path[i + 1];
    const dx = b.x - a.x, dy = b.y - a.y;
    const dist = Math.sqrt(dx * dx + dy * dy);
    const steps = Math.floor(dist / 18);
    const angle = Math.atan2(dy, dx);
    for (let s = 1; s < steps; s++) {
      const t = s / steps;
      const fx = a.x + dx * t + (Math.random() - 0.5) * 4;
      const fy = a.y + dy * t + (Math.random() - 0.5) * 4;
      const side = s % 2 === 0 ? 1 : -1;
      const ox = Math.sin(angle) * side * 3;
      const oy = -Math.cos(angle) * side * 3;
      svg.appendChild(rc.ellipse(fx + ox, fy + oy, 5, 8, {
        fill: 'rgba(139,26,26,0.3)', fillStyle: 'solid',
        stroke: 'rgba(139,26,26,0.15)', strokeWidth: 0.5,
        roughness: 1.5
      }));
    }
  }
}

// ═══════════════════════════════════════
// LAYER 7c: Visited markers (red X)
// ═══════════════════════════════════════

if (mapData.visited) {
  mapData.visited.forEach(id => {
    const n = nodes[id];
    if (!n) return;
    const s = 10;
    svg.appendChild(rc.line(n.x - s, n.y - s, n.x + s, n.y + s, {
      stroke: 'rgba(139,26,26,0.6)', strokeWidth: 2.5, roughness: 1.5
    }));
    svg.appendChild(rc.line(n.x + s, n.y - s, n.x - s, n.y + s, {
      stroke: 'rgba(139,26,26,0.6)', strokeWidth: 2.5, roughness: 1.5
    }));
  });
}

// ═══════════════════════════════════════
// LAYER 8: Nodes
// ═══════════════════════════════════════

function closeTooltip() {
  tooltip.classList.remove('visible', 'has-desc');
  delete tooltip.dataset.pinned;
}

Object.entries(nodes).forEach(([id, node]) => {
  const color = COLORS[node.terrain];
  const isCity = node.terrain === 'city';
  const isSpecialCity = node.label === 'Hilltop' || node.label === 'Lhuvenhead';
  const isPlayer = id === mapData.playerPosition;
  const r = isCity ? 18 : isSpecialCity ? 14 : 11;

  if (!isCity) {
    let shape;
    if (node.terrain === 'mountain') {
      shape = rc.polygon([
        [node.x, node.y - r - 3], [node.x - r, node.y + r*0.6], [node.x + r, node.y + r*0.6]
      ], {
        fill: color.bg, fillStyle:'hachure', fillWeight:0.7, hachureGap:3,
        stroke: color.stroke, strokeWidth:2, roughness:1.5
      });
    } else if (node.terrain === 'river') {
      shape = rc.circle(node.x, node.y, r*2, {
        fill: color.bg, fillStyle:'solid',
        stroke: color.stroke, strokeWidth:2, roughness:1.2
      });
    } else if (node.terrain === 'road') {
      shape = rc.rectangle(node.x - r, node.y - r, r*2, r*2, {
        fill: color.bg, fillStyle:'solid',
        stroke: color.stroke, strokeWidth:2, roughness:1.5
      });
    } else {
      // Forest: parchment-filled triangle with dark border to pop against trees
      shape = rc.polygon([
        [node.x, node.y - r - 3], [node.x - r, node.y + r*0.6], [node.x + r, node.y + r*0.6]
      ], {
        fill: color.bg, fillStyle:'solid',
        stroke: color.stroke, strokeWidth:2.5, roughness:1.5
      });
      svg.appendChild(shape);
      // Inner green accent
      const ri = r * 0.6;
      svg.appendChild(rc.polygon([
        [node.x, node.y - ri - 2], [node.x - ri, node.y + ri*0.5], [node.x + ri, node.y + ri*0.5]
      ], {
        fill: 'rgba(50,95,55,0.4)', fillStyle:'hachure', fillWeight:0.6, hachureGap:3,
        stroke: 'none', roughness:1.5
      }));
      shape = null;
    }
    if (shape) svg.appendChild(shape);
  }

  if (isSpecialCity) {
    svg.appendChild(rc.rectangle(node.x - r, node.y - r, r*2, r*2, {
      fill: 'rgba(184,144,77,0.2)', fillStyle:'solid',
      stroke: '#b8904d', strokeWidth:2, roughness:1
    }));
  }

  // Player marker
  if (isPlayer) {
    const glow = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
    glow.setAttribute('cx', node.x);
    glow.setAttribute('cy', node.y);
    glow.setAttribute('r', r + 12);
    glow.setAttribute('fill', 'rgba(139,26,26,0.35)');
    glow.setAttribute('class', 'player-pulse');
    svg.appendChild(glow);
    svg.appendChild(rc.circle(node.x, node.y, 12, {
      fill:'#8b1a1a', fillStyle:'solid',
      stroke:'#5a0f0f', strokeWidth:2.5, roughness:0.5
    }));
  }

  // Label
  const t = document.createElementNS('http://www.w3.org/2000/svg', 'text');
  t.setAttribute('x', node.x);
  t.setAttribute('y', isCity ? node.y + 50 : isSpecialCity ? node.y + r + 16 : node.y + r + 12);
  t.setAttribute('text-anchor', 'middle');
  t.setAttribute('font-family', isCity || isSpecialCity ? "'Cinzel Decorative', serif" : "'Crimson Text', serif");
  t.setAttribute('font-size', isCity ? '15' : isSpecialCity ? '11' : '9');
  t.setAttribute('font-weight', isCity || isSpecialCity ? '700' : '600');
  t.setAttribute('fill', isCity ? '#5a0f0f' : isSpecialCity ? '#5a4020' : '#3d342a');
  t.textContent = node.label;
  svg.appendChild(t);

});

// ═══════════════════════════════════════
// Interaction layer (HTML overlay, not SVG)
// ═══════════════════════════════════════

// Use wrapper directly for interactions (no overlay div that blocks scroll)

const nodeList = Object.entries(nodes).map(([id, node]) => {
  const isPlayer = id === mapData.playerPosition;
  const isCity = node.terrain === 'city';
  const isSpecialCity = node.label === 'Hilltop' || node.label === 'Lhuvenhead';
  const r = isCity ? 18 : isSpecialCity ? 14 : 11;
  return { id, node, isPlayer, hitR: Math.max(r, 20) };
});

function svgCoordsFromEvent(ev) {
  const svgRect = svg.getBoundingClientRect();
  const scale = 1400 / svgRect.width;
  return {
    x: (ev.clientX - svgRect.left) * scale,
    y: (ev.clientY - svgRect.top) * scale
  };
}

function findNode(svgX, svgY) {
  let best = null, bestDist = Infinity;
  for (const entry of nodeList) {
    const dx = svgX - entry.node.x, dy = svgY - entry.node.y;
    const dist = Math.sqrt(dx*dx + dy*dy);
    if (dist < entry.hitR * 1.5 && dist < bestDist) {
      best = entry; bestDist = dist;
    }
  }
  return best;
}

function buildTooltipHTML(node, isPlayer) {
  const tn = TERRAIN_NAMES[node.terrain], th = TERRAIN_HOURS[node.terrain];
  const here = isPlayer ? ' — <b>Estáis aquí</b>' : '';
  let html = `<b>${node.label}</b> · ${tn} (${th})${here}`;
  if (node.desc) html += `<span class="tooltip-desc">${node.desc}</span>`;
  return html;
}

function showTooltip(entry, clientX, clientY) {
  tooltip.innerHTML = buildTooltipHTML(entry.node, entry.isPlayer);
  if (entry.node.desc) tooltip.classList.add('has-desc');
  else tooltip.classList.remove('has-desc');
  tooltip.classList.add('visible');
  const rect = wrapper.getBoundingClientRect();
  tooltip.style.left = (clientX - rect.left + 14) + 'px';
  tooltip.style.top = (clientY - rect.top - 32) + 'px';
}

// Desktop: hover via overlay
wrapper.addEventListener('mousemove', ev => {
  if (tooltip.dataset.pinned) return;
  const { x, y } = svgCoordsFromEvent(ev);
  const entry = findNode(x, y);
  if (entry) {
    wrapper.style.cursor = 'pointer';
    showTooltip(entry, ev.clientX, ev.clientY);
  } else {
    wrapper.style.cursor = '';
    tooltip.classList.remove('visible', 'has-desc');
  }
});
wrapper.addEventListener('mouseleave', () => {
  if (!tooltip.dataset.pinned) tooltip.classList.remove('visible', 'has-desc');
});

// Click/tap: pin tooltip
wrapper.addEventListener('click', ev => {
  const { x, y } = svgCoordsFromEvent(ev);
  const entry = findNode(x, y);
  const wasPinned = tooltip.dataset.pinned;
  closeTooltip();
  if (!entry || wasPinned === entry.id) return;
  showTooltip(entry, ev.clientX, ev.clientY);
  tooltip.dataset.pinned = entry.id;
});

// ═══════════════════════════════════════
// LAYER 9: Compass rose
// ═══════════════════════════════════════

const cx = 1365, cy = 500;
// Diamond shape
svg.appendChild(rc.polygon([
  [cx, cy-22], [cx+10, cy], [cx, cy+22], [cx-10, cy]
], {
  fill: 'rgba(139,26,26,0.15)', fillStyle:'solid',
  stroke: 'rgba(139,26,26,0.4)', strokeWidth:1.5, roughness:1
}));
svg.appendChild(rc.line(cx, cy-25, cx, cy+25, {
  stroke:'rgba(139,26,26,0.4)', strokeWidth:1.5, roughness:1
}));
svg.appendChild(rc.line(cx-18, cy, cx+18, cy, {
  stroke:'rgba(139,26,26,0.4)', strokeWidth:1.5, roughness:1
}));
const nLbl = document.createElementNS('http://www.w3.org/2000/svg', 'text');
nLbl.setAttribute('x', cx);
nLbl.setAttribute('y', cy - 30);
nLbl.setAttribute('text-anchor', 'middle');
nLbl.setAttribute('font-family', "'Cinzel Decorative', serif");
nLbl.setAttribute('font-size', '12');
nLbl.setAttribute('font-weight', '700');
nLbl.setAttribute('fill', 'rgba(139,26,26,0.5)');
nLbl.textContent = 'N';
svg.appendChild(nLbl);

// ═══════════════════════════════════════
// LAYER 10: Creatures & decorations
// ═══════════════════════════════════════

const creatureAlpha = 0.35;
const cStroke = `rgba(70,45,20,${creatureAlpha})`;
const cFill = `rgba(70,45,20,${creatureAlpha * 0.4})`;

// --- Wolf (forest, near B4-B5 area) ---
function drawWolf(x, y, s, flip) {
  const f = flip ? -1 : 1;
  // Body
  svg.appendChild(rc.path(`M ${x} ${y}
    C ${x + f*s*0.3} ${y - s*0.15}, ${x + f*s*0.7} ${y - s*0.2}, ${x + f*s} ${y - s*0.1}
    L ${x + f*s*1.1} ${y + s*0.1}
    C ${x + f*s*0.7} ${y + s*0.15}, ${x + f*s*0.3} ${y + s*0.15}, ${x} ${y + s*0.1} Z`, {
    fill: cFill, fillStyle: 'hachure', fillWeight: 0.4, hachureGap: 2,
    stroke: cStroke, strokeWidth: 1.2, roughness: 1.5
  }));
  // Head
  svg.appendChild(rc.circle(x + f*s*1.15, y - s*0.05, s*0.3, {
    fill: cFill, fillStyle: 'solid',
    stroke: cStroke, strokeWidth: 1, roughness: 1.5
  }));
  // Ears
  svg.appendChild(rc.line(x + f*s*1.1, y - s*0.18, x + f*s*1.05, y - s*0.35, {
    stroke: cStroke, strokeWidth: 1, roughness: 1.5
  }));
  svg.appendChild(rc.line(x + f*s*1.2, y - s*0.18, x + f*s*1.18, y - s*0.33, {
    stroke: cStroke, strokeWidth: 1, roughness: 1.5
  }));
  // Legs (4)
  [[0.2,0],[0.4,0],[0.7,0],[0.9,0]].forEach(([lx]) => {
    svg.appendChild(rc.line(x + f*s*lx, y + s*0.1, x + f*s*lx, y + s*0.35, {
      stroke: cStroke, strokeWidth: 1.2, roughness: 1
    }));
  });
  // Tail
  svg.appendChild(rc.path(`M ${x} ${y} C ${x - f*s*0.1} ${y - s*0.1}, ${x - f*s*0.2} ${y - s*0.25}, ${x - f*s*0.15} ${y - s*0.35}`, {
    stroke: cStroke, strokeWidth: 1.2, roughness: 2, fill: 'none'
  }));
}
drawWolf(475, 260, 18, false);
drawWolf(820, 250, 15, true);

// --- Serpent (river, near R6-R7) ---
function drawSerpent(x, y, s) {
  // Wavy body
  svg.appendChild(rc.path(
    `M ${x} ${y} C ${x+s*0.3} ${y-s*0.2}, ${x+s*0.5} ${y+s*0.2}, ${x+s*0.8} ${y}
     C ${x+s*1.1} ${y-s*0.2}, ${x+s*1.3} ${y+s*0.15}, ${x+s*1.5} ${y-s*0.05}`, {
    stroke: 'rgba(30,70,100,0.35)', strokeWidth: 2.5, roughness: 1.8, fill: 'none'
  }));
  // Head
  svg.appendChild(rc.circle(x + s*1.55, y - s*0.05, s*0.18, {
    fill: 'rgba(30,70,100,0.2)', fillStyle: 'solid',
    stroke: 'rgba(30,70,100,0.4)', strokeWidth: 1.5, roughness: 1
  }));
  // Eye
  svg.appendChild(rc.circle(x + s*1.58, y - s*0.08, s*0.04, {
    fill: 'rgba(139,26,26,0.5)', fillStyle: 'solid',
    stroke: 'none', roughness: 0.5
  }));
}
drawSerpent(600, 380, 25);

// --- Orc skull with crossed axes (road, near C7-C8) ---
function drawSkull(x, y, s) {
  // Skull
  svg.appendChild(rc.circle(x, y, s*0.7, {
    fill: 'rgba(100,75,45,0.15)', fillStyle: 'solid',
    stroke: `rgba(100,75,45,${creatureAlpha})`, strokeWidth: 1.5, roughness: 1.5
  }));
  // Jaw
  svg.appendChild(rc.arc(x, y + s*0.1, s*0.4, s*0.25, 0, Math.PI, false, {
    stroke: `rgba(100,75,45,${creatureAlpha})`, strokeWidth: 1.2, roughness: 1.5, fill: 'none'
  }));
  // Eyes
  svg.appendChild(rc.circle(x - s*0.1, y - s*0.05, s*0.08, {
    fill: `rgba(139,26,26,${creatureAlpha})`, fillStyle: 'solid', stroke: 'none', roughness: 0.8
  }));
  svg.appendChild(rc.circle(x + s*0.1, y - s*0.05, s*0.08, {
    fill: `rgba(139,26,26,${creatureAlpha})`, fillStyle: 'solid', stroke: 'none', roughness: 0.8
  }));
  // Crossed axes behind
  svg.appendChild(rc.line(x - s*0.5, y - s*0.5, x + s*0.5, y + s*0.5, {
    stroke: `rgba(100,75,45,${creatureAlpha * 0.7})`, strokeWidth: 2, roughness: 1.5
  }));
  svg.appendChild(rc.line(x + s*0.5, y - s*0.5, x - s*0.5, y + s*0.5, {
    stroke: `rgba(100,75,45,${creatureAlpha * 0.7})`, strokeWidth: 2, roughness: 1.5
  }));
  // Axe heads (rough triangles at ends)
  [[s*0.5, -s*0.5], [-s*0.5, -s*0.5]].forEach(([ax, ay]) => {
    svg.appendChild(rc.polygon([
      [x+ax, y+ay], [x+ax-s*0.12, y+ay+s*0.15], [x+ax+s*0.12, y+ay+s*0.15]
    ], {
      fill: `rgba(100,75,45,${creatureAlpha * 0.5})`, fillStyle: 'solid',
      stroke: `rgba(100,75,45,${creatureAlpha * 0.7})`, strokeWidth: 1, roughness: 1.5
    }));
  });
}
drawSkull(790, 470, 22);

// --- Eagle (mountain, near M1-M2) ---
function drawEagle(x, y, s) {
  // Body
  svg.appendChild(rc.path(
    `M ${x} ${y} C ${x+s*0.1} ${y-s*0.1}, ${x+s*0.15} ${y-s*0.05}, ${x+s*0.2} ${y}`, {
    stroke: 'rgba(90,70,50,0.4)', strokeWidth: 2, roughness: 1, fill: 'none'
  }));
  // Left wing (upswept)
  svg.appendChild(rc.path(
    `M ${x} ${y} C ${x-s*0.3} ${y-s*0.4}, ${x-s*0.6} ${y-s*0.5}, ${x-s*0.8} ${y-s*0.3}`, {
    stroke: 'rgba(90,70,50,0.35)', strokeWidth: 1.8, roughness: 1.5, fill: 'none'
  }));
  // Right wing
  svg.appendChild(rc.path(
    `M ${x+s*0.2} ${y} C ${x+s*0.5} ${y-s*0.4}, ${x+s*0.8} ${y-s*0.5}, ${x+s} ${y-s*0.3}`, {
    stroke: 'rgba(90,70,50,0.35)', strokeWidth: 1.8, roughness: 1.5, fill: 'none'
  }));
  // Head
  svg.appendChild(rc.circle(x + s*0.1, y - s*0.08, s*0.08, {
    fill: 'rgba(90,70,50,0.25)', fillStyle: 'solid',
    stroke: 'rgba(90,70,50,0.4)', strokeWidth: 1, roughness: 1
  }));
}
drawEagle(960, 45, 30);
drawEagle(1120, 55, 22);

// --- War banner / flag (near Sundabar) ---
function drawBanner(x, y, s) {
  // Pole
  svg.appendChild(rc.line(x, y, x, y - s*1.5, {
    stroke: 'rgba(90,60,30,0.5)', strokeWidth: 2, roughness: 1
  }));
  // Flag
  svg.appendChild(rc.polygon([
    [x, y - s*1.5], [x + s*0.6, y - s*1.2], [x + s*0.5, y - s*0.9], [x, y - s*1.1]
  ], {
    fill: 'rgba(139,26,26,0.3)', fillStyle: 'hachure',
    fillWeight: 0.5, hachureGap: 3,
    stroke: 'rgba(139,26,26,0.45)', strokeWidth: 1.2, roughness: 2
  }));
}
drawBanner(1200, 300, 20);
drawBanner(115, 400, 18);

// --- Danger markers (small crossed swords) ---
function drawDanger(x, y, s) {
  svg.appendChild(rc.line(x - s, y - s, x + s, y + s, {
    stroke: 'rgba(139,26,26,0.25)', strokeWidth: 1.5, roughness: 1.5
  }));
  svg.appendChild(rc.line(x + s, y - s, x - s, y + s, {
    stroke: 'rgba(139,26,26,0.25)', strokeWidth: 1.5, roughness: 1.5
  }));
}
drawDanger(350, 400, 6);
drawDanger(680, 380, 6);
drawDanger(1000, 160, 6);

// --- Dragon (flying over mountains, large, dramatic) ---
function drawDragon(x, y, s) {
  const a = 'rgba(90,20,20,0.3)';
  const aS = 'rgba(90,20,20,0.4)';
  // Body (elongated)
  svg.appendChild(rc.path(
    `M ${x} ${y} C ${x+s*0.4} ${y-s*0.1}, ${x+s*0.8} ${y+s*0.05}, ${x+s*1.2} ${y-s*0.1}`, {
    stroke: aS, strokeWidth: 3, roughness: 1.2, fill: 'none'
  }));
  // Left wing (large sweep)
  svg.appendChild(rc.path(
    `M ${x+s*0.2} ${y} C ${x-s*0.1} ${y-s*0.5}, ${x-s*0.5} ${y-s*0.8}, ${x-s*0.9} ${y-s*0.5}
     L ${x-s*0.4} ${y-s*0.15} L ${x+s*0.2} ${y}`, {
    fill: a, fillStyle: 'hachure', fillWeight: 0.4, hachureGap: 3,
    stroke: aS, strokeWidth: 1.5, roughness: 2
  }));
  // Right wing
  svg.appendChild(rc.path(
    `M ${x+s*0.8} ${y} C ${x+s*1.1} ${y-s*0.5}, ${x+s*1.5} ${y-s*0.8}, ${x+s*1.9} ${y-s*0.5}
     L ${x+s*1.4} ${y-s*0.15} L ${x+s*0.8} ${y}`, {
    fill: a, fillStyle: 'hachure', fillWeight: 0.4, hachureGap: 3,
    stroke: aS, strokeWidth: 1.5, roughness: 2
  }));
  // Neck + head
  svg.appendChild(rc.path(
    `M ${x+s*1.2} ${y-s*0.1} C ${x+s*1.35} ${y-s*0.25}, ${x+s*1.4} ${y-s*0.35}, ${x+s*1.5} ${y-s*0.3}`, {
    stroke: aS, strokeWidth: 2.5, roughness: 1.5, fill: 'none'
  }));
  // Head
  svg.appendChild(rc.circle(x+s*1.55, y-s*0.3, s*0.15, {
    fill: a, fillStyle: 'solid', stroke: aS, strokeWidth: 1.5, roughness: 1
  }));
  // Tail
  svg.appendChild(rc.path(
    `M ${x} ${y} C ${x-s*0.2} ${y+s*0.15}, ${x-s*0.4} ${y+s*0.3}, ${x-s*0.55} ${y+s*0.2}`, {
    stroke: aS, strokeWidth: 2, roughness: 2, fill: 'none'
  }));
  // Eye
  svg.appendChild(rc.circle(x+s*1.57, y-s*0.32, s*0.03, {
    fill: 'rgba(200,50,20,0.6)', fillStyle: 'solid', stroke: 'none', roughness: 0.5
  }));
}
drawDragon(350, 60, 35);

// --- Watermill (on the river near R4-R5) ---
function drawMill(x, y, s) {
  // Building
  svg.appendChild(rc.rectangle(x - s*0.4, y - s*0.5, s*0.8, s*0.7, {
    fill: 'rgba(120,90,60,0.2)', fillStyle: 'cross-hatch',
    fillWeight: 0.4, hachureGap: 3,
    stroke: 'rgba(90,60,30,0.5)', strokeWidth: 1.5, roughness: 1.5
  }));
  // Roof
  svg.appendChild(rc.polygon([
    [x, y - s*0.8], [x - s*0.5, y - s*0.5], [x + s*0.5, y - s*0.5]
  ], {
    fill: 'rgba(100,70,40,0.25)', fillStyle: 'solid',
    stroke: 'rgba(90,60,30,0.45)', strokeWidth: 1.2, roughness: 1.5
  }));
  // Water wheel (circle)
  svg.appendChild(rc.circle(x + s*0.55, y, s*0.4, {
    fill: 'none',
    stroke: 'rgba(90,60,30,0.45)', strokeWidth: 1.5, roughness: 1.5
  }));
  // Wheel spokes
  for (let angle = 0; angle < Math.PI * 2; angle += Math.PI / 3) {
    const wx = x + s*0.55 + Math.cos(angle) * s*0.2;
    const wy = y + Math.sin(angle) * s*0.2;
    svg.appendChild(rc.line(x + s*0.55, y, wx, wy, {
      stroke: 'rgba(90,60,30,0.35)', strokeWidth: 1, roughness: 1
    }));
  }
}
drawMill(455, 375, 18);

// --- Stone bridge (over river near R3) ---
function drawBridge(x, y, s) {
  // Arch
  svg.appendChild(rc.arc(x, y, s*1.2, s*0.6, Math.PI, 2*Math.PI, false, {
    fill: 'rgba(120,100,80,0.15)', fillStyle: 'solid',
    stroke: 'rgba(90,70,50,0.4)', strokeWidth: 2, roughness: 1.5
  }));
  // Road surface
  svg.appendChild(rc.line(x - s*0.6, y - s*0.05, x + s*0.6, y - s*0.05, {
    stroke: 'rgba(90,70,50,0.35)', strokeWidth: 3, roughness: 1.5
  }));
  // Pillars
  svg.appendChild(rc.line(x - s*0.5, y, x - s*0.5, y + s*0.3, {
    stroke: 'rgba(90,70,50,0.4)', strokeWidth: 2, roughness: 1
  }));
  svg.appendChild(rc.line(x + s*0.5, y, x + s*0.5, y + s*0.3, {
    stroke: 'rgba(90,70,50,0.4)', strokeWidth: 2, roughness: 1
  }));
}
drawBridge(290, 385, 16);

// --- Campfire (forest clearing) ---
function drawCampfire(x, y, s) {
  // Logs
  svg.appendChild(rc.line(x - s*0.4, y + s*0.1, x + s*0.4, y + s*0.1, {
    stroke: 'rgba(90,60,30,0.5)', strokeWidth: 2.5, roughness: 1
  }));
  svg.appendChild(rc.line(x - s*0.3, y + s*0.2, x + s*0.3, y + s*0.2, {
    stroke: 'rgba(90,60,30,0.4)', strokeWidth: 2, roughness: 1
  }));
  // Flames
  svg.appendChild(rc.path(
    `M ${x-s*0.15} ${y+s*0.1} C ${x-s*0.1} ${y-s*0.2}, ${x} ${y-s*0.4}, ${x+s*0.05} ${y-s*0.15}`, {
    stroke: 'rgba(200,100,20,0.35)', strokeWidth: 1.5, roughness: 2, fill: 'none'
  }));
  svg.appendChild(rc.path(
    `M ${x+s*0.1} ${y+s*0.1} C ${x+s*0.15} ${y-s*0.15}, ${x+s*0.05} ${y-s*0.35}, ${x-s*0.05} ${y-s*0.1}`, {
    stroke: 'rgba(220,80,20,0.3)', strokeWidth: 1.2, roughness: 2, fill: 'none'
  }));
  // Sparks
  [[x-s*0.05, y-s*0.45], [x+s*0.1, y-s*0.5], [x-s*0.12, y-s*0.38]].forEach(([sx, sy]) => {
    svg.appendChild(rc.circle(sx, sy, 1.5, {
      fill: 'rgba(220,120,20,0.3)', fillStyle: 'solid', stroke: 'none', roughness: 0.5
    }));
  });
}
drawCampfire(640, 260, 12);

// --- Deer (forest, small silhouette) ---
function drawDeer(x, y, s) {
  // Body
  svg.appendChild(rc.path(
    `M ${x} ${y} C ${x+s*0.3} ${y-s*0.1}, ${x+s*0.6} ${y-s*0.08}, ${x+s*0.8} ${y}`, {
    stroke: cStroke, strokeWidth: 1.5, roughness: 1.5, fill: 'none'
  }));
  // Neck
  svg.appendChild(rc.line(x+s*0.8, y, x+s*0.9, y-s*0.3, {
    stroke: cStroke, strokeWidth: 1.2, roughness: 1
  }));
  // Head
  svg.appendChild(rc.circle(x+s*0.92, y-s*0.35, s*0.08, {
    fill: cFill, fillStyle: 'solid', stroke: cStroke, strokeWidth: 1, roughness: 1
  }));
  // Antlers
  svg.appendChild(rc.line(x+s*0.9, y-s*0.4, x+s*0.82, y-s*0.6, {
    stroke: cStroke, strokeWidth: 0.8, roughness: 1.5
  }));
  svg.appendChild(rc.line(x+s*0.85, y-s*0.52, x+s*0.78, y-s*0.58, {
    stroke: cStroke, strokeWidth: 0.8, roughness: 1.5
  }));
  svg.appendChild(rc.line(x+s*0.94, y-s*0.4, x+s*1.02, y-s*0.6, {
    stroke: cStroke, strokeWidth: 0.8, roughness: 1.5
  }));
  svg.appendChild(rc.line(x+s*0.99, y-s*0.52, x+s*1.06, y-s*0.58, {
    stroke: cStroke, strokeWidth: 0.8, roughness: 1.5
  }));
  // Legs
  [[0.15],[0.35],[0.55],[0.7]].forEach(([lx]) => {
    svg.appendChild(rc.line(x+s*lx, y, x+s*lx, y+s*0.25, {
      stroke: cStroke, strokeWidth: 1, roughness: 1
    }));
  });
}
drawDeer(170, 260, 16);
drawDeer(930, 230, 14);

// --- Mushrooms (forest floor detail) ---
function drawMushroom(x, y, s) {
  // Stem
  svg.appendChild(rc.line(x, y, x, y - s*0.5, {
    stroke: 'rgba(120,90,60,0.35)', strokeWidth: 1.5, roughness: 1
  }));
  // Cap
  svg.appendChild(rc.arc(x, y - s*0.5, s*0.6, s*0.35, Math.PI, 2*Math.PI, true, {
    fill: 'rgba(160,40,40,0.2)', fillStyle: 'solid',
    stroke: 'rgba(120,60,40,0.35)', strokeWidth: 1, roughness: 1.5
  }));
  // Spots
  svg.appendChild(rc.circle(x - s*0.08, y - s*0.6, s*0.04, {
    fill: 'rgba(232,220,200,0.4)', fillStyle: 'solid', stroke: 'none', roughness: 0.5
  }));
  svg.appendChild(rc.circle(x + s*0.1, y - s*0.55, s*0.03, {
    fill: 'rgba(232,220,200,0.35)', fillStyle: 'solid', stroke: 'none', roughness: 0.5
  }));
}
drawMushroom(310, 260, 10);
drawMushroom(560, 255, 8);
drawMushroom(730, 258, 9);

// --- Ruined cart (road detail) ---
function drawCart(x, y, s) {
  // Body
  svg.appendChild(rc.rectangle(x - s*0.5, y - s*0.3, s, s*0.4, {
    fill: 'rgba(100,75,45,0.12)', fillStyle: 'solid',
    stroke: 'rgba(100,75,45,0.3)', strokeWidth: 1.5, roughness: 2
  }));
  // Wheels
  svg.appendChild(rc.circle(x - s*0.3, y + s*0.2, s*0.2, {
    fill: 'none', stroke: 'rgba(100,75,45,0.3)', strokeWidth: 1.5, roughness: 1.5
  }));
  svg.appendChild(rc.circle(x + s*0.3, y + s*0.2, s*0.2, {
    fill: 'none', stroke: 'rgba(100,75,45,0.3)', strokeWidth: 1.5, roughness: 1.5
  }));
  // Broken axle (tilted)
  svg.appendChild(rc.line(x + s*0.5, y - s*0.3, x + s*0.7, y - s*0.5, {
    stroke: 'rgba(100,75,45,0.25)', strokeWidth: 1.5, roughness: 2
  }));
}
drawCart(590, 460, 16);

// --- Fish jumping (river detail) ---
function drawFish(x, y, s) {
  // Body arc
  svg.appendChild(rc.path(
    `M ${x} ${y} C ${x+s*0.2} ${y-s*0.4}, ${x+s*0.5} ${y-s*0.4}, ${x+s*0.6} ${y}`, {
    stroke: 'rgba(42,90,122,0.35)', strokeWidth: 1.5, roughness: 1.5, fill: 'none'
  }));
  // Tail
  svg.appendChild(rc.polygon([
    [x, y], [x-s*0.1, y-s*0.12], [x-s*0.1, y+s*0.12]
  ], {
    fill: 'rgba(42,90,122,0.2)', fillStyle: 'solid',
    stroke: 'rgba(42,90,122,0.3)', strokeWidth: 1, roughness: 1.5
  }));
  // Splash drops
  svg.appendChild(rc.circle(x+s*0.3, y-s*0.5, 1.5, {
    fill: 'rgba(42,90,122,0.25)', fillStyle: 'solid', stroke: 'none', roughness: 0.5
  }));
  svg.appendChild(rc.circle(x+s*0.4, y-s*0.45, 1, {
    fill: 'rgba(42,90,122,0.2)', fillStyle: 'solid', stroke: 'none', roughness: 0.5
  }));
}
drawFish(180, 345, 14);
drawFish(850, 300, 12);
</script>
