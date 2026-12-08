<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>HAY Cafe POS — Algorithm Flowchart</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background: #0f172a;
      color: #e2e8f0;
      display: flex;
      flex-direction: column;
      min-height: 100vh;
    }
    header {
      padding: 14px 20px;
      background: #1e293b;
      border-bottom: 1px solid #334155;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }
    header h1 {
      margin: 0;
      font-size: 1.1rem;
      color: #f8fafc;
    }
    .controls {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
    }
    button {
      background: #0f172a;
      color: #cbd5e1;
      border: 1px solid #475569;
      border-radius: 6px;
      padding: 6px 11px;
      font-size: 0.82rem;
      cursor: pointer;
    }
    button.active {
      background: #0284c7;
      border-color: #38bdf8;
      color: #ffffff;
      font-weight: 600;
    }
    .workspace {
      display: grid;
      grid-template-columns: 1fr 310px;
      flex: 1;
      min-height: 520px;
    }
    @media (max-width: 860px) {
      .workspace { grid-template-columns: 1fr; }
    }
    .canvas-wrap {
      position: relative;
      overflow: auto;
      padding: 16px;
    }
    svg {
      display: block;
      background: #0b1120;
      border: 1px solid #1e293b;
      border-radius: 10px;
    }
    aside {
      background: #1e293b;
      border-left: 1px solid #334155;
      padding: 16px;
    }
    aside h2 {
      margin: 0 0 8px;
      font-size: 0.98rem;
      color: #38bdf8;
    }
    aside p {
      margin: 0 0 12px;
      font-size: 0.86rem;
      line-height: 1.45;
      color: #cbd5e1;
    }
    .badge {
      display: inline-block;
      font-size: 0.75rem;
      padding: 2px 8px;
      border-radius: 999px;
      background: #0f172a;
      border: 1px solid #475569;
      color: #93c5fd;
      margin-bottom: 10px;
    }
    .legend {
      margin-top: 14px;
      padding-top: 12px;
      border-top: 1px solid #334155;
      font-size: 0.8rem;
      color: #94a3b8;
    }
    .legend div { margin-bottom: 6px; }
  </style>
</head>
<body>
  <header>
    <h1>HAY Cafe POS &amp; Ordering System — Algorithm Flowchart</h1>
    <div class="controls" id="stageButtons"></div>
  </header>

  <div class="workspace">
    <div class="canvas-wrap">
      <svg id="chart" width="1120" height="720" viewBox="0 0 1120 720"></svg>
    </div>
    <aside id="inspector">
      <div class="badge" id="nodeStage">Stage</div>
      <h2 id="nodeTitle">Click or hover a node</h2>
      <p id="nodeDesc">Select any flowchart node to view its algorithmic rule, tie-breaker, or cleanup condition.</p>
      <div class="legend">
        <div><strong>Rounded Terminal:</strong> Start / End</div>
        <div><strong>Rectangle:</strong> Algorithmic Process</div>
        <div><strong>Diamond:</strong> Decision / Condition</div>
        <div><strong>Parallelogram:</strong> Input / Output</div>
      </div>
    </aside>
  </div>

  <script>
    const STAGES = [
      { id: "all", label: "All Algorithms" },
      { id: "priority", label: "Priority & Pricing" },
      { id: "fulfillment", label: "Fulfillment & Undo" },
      { id: "sortsearch", label: "Merge Sort & Search" },
      { id: "cleanup", label: "Export & Cleanup" }
    ];

    const NODES = [
      { id: "n1", shape: "terminal", stage: "all", x: 150, y: 55, w: 150, h: 42,
        title: "Start System",
        desc: "Initialize empty queue, active list, undo stack, hierarchy tree, 3x3 matrix, and zero live allocations." },
      { id: "n2", shape: "io", stage: "all", x: 150, y: 140, w: 210, h: 48,
        title: "Read Menu Choice (1-8)",
        desc: "Display options 1-8 and read selection. If end-of-input (EOF) occurs, route directly to exit summary (Option 6)." },

      // Priority & Pricing
      { id: "n3", shape: "decision", stage: "priority", x: 150, y: 245, w: 190, h: 58,
        title: "Order ID Unique?",
        desc: "Verify the requested Order ID is not already present in the incoming queue or active order list." },
      { id: "n4", shape: "io", stage: "priority", x: 390, y: 245, w: 200, h: 48,
        title: "Input Order & Customer Info",
        desc: "Collect customer name, order type (Dine-in, Take-out, Delivery), customer type, unique items/quantities, and payment method." },
      { id: "n5", shape: "decision", stage: "priority", x: 630, y: 245, w: 180, h: 58,
        title: "Customer Type?",
        desc: "Maps customer category to priority level and discount eligibility: PWD (prio 2, 20% off), Senior Citizen (prio 1, 20% off), Pregnant (prio 1, 0% off), Regular (prio 0, 0% off)." },
      { id: "n6", shape: "process", stage: "priority", x: 870, y: 245, w: 205, h: 52,
        title: "Compute Totals & Enqueue",
        desc: "Sum item price * quantity, apply 20% discount only for PWD/Senior, compute net total, assign arrival sequence (seq), and insert ahead of lower priorities or later seq ties." },

      // Fulfillment & Undo
      { id: "n7", shape: "process", stage: "fulfillment", x: 150, y: 385, w: 210, h: 52,
        title: "Process Next Order (Opt 2)",
        desc: "If queue is non-empty, pop highest-priority / earliest-seq order, assign employee ID, append to active list, increment [order_type][priority] grid cell, and push PROCESS to undo stack." },
      { id: "n8", shape: "process", stage: "fulfillment", x: 410, y: 385, w: 205, h: 52,
        title: "Remove Active Order (Opt 8)",
        desc: "Locate order ID in active list, unlink and free its node, decrement [order_type][priority] grid cell, and push REMOVE to undo stack." },
      { id: "n9", shape: "decision", stage: "fulfillment", x: 665, y: 385, w: 185, h: 58,
        title: "Undo Action Type?",
        desc: "Pop top undo entry: PROCESS removes from active list, decrements grid, clears employee ID, and re-inserts into queue preserving original priority & seq; REMOVE restores to active list and increments grid." },

      // Merge Sort & Search
      { id: "n10", shape: "process", stage: "sortsearch", x: 150, y: 520, w: 215, h: 52,
        title: "Merge Sort Active IDs (Opt 4)",
        desc: "If active list is non-empty, copy active node pointers to temporary arrays, recursively split and merge by order ID in O(n log n), and record comparisons and element moves." },
      { id: "n11", shape: "decision", stage: "sortsearch", x: 425, y: 520, w: 185, h: 58,
        title: "Search Target Order ID?",
        desc: "If target ID is non-zero, run binary search on the sorted range: compare midpoint, halve low/high bounds each step until found or low > high." },
      { id: "n12", shape: "process", stage: "sortsearch", x: 675, y: 520, w: 205, h: 52,
        title: "Free Temp Sort Arrays",
        desc: "Release temporary pointer and merge working arrays before returning to the main menu." },

      // Export & Cleanup
      { id: "n13", shape: "process", stage: "cleanup", x: 150, y: 645, w: 215, h: 52,
        title: "Dashboard & SQL Export (Opt 6)",
        desc: "Compute 3x3 matrix totals, queue/active counts, net sales, discounts, and pregnant order count; export menu and active orders to SQL file." },
      { id: "n14", shape: "decision", stage: "cleanup", x: 430, y: 645, w: 195, h: 58,
        title: "Live Allocations == 0?",
        desc: "Free queue, active list, undo stack, and hierarchy tree (post-order), then verify that live dynamic allocations equal zero." },
      { id: "n15", shape: "terminal", stage: "cleanup", x: 700, y: 645, w: 160, h: 42,
        title: "End Program",
        desc: "Exit cleanly after reporting zero memory leaks or leak detection status." }
    ];

    const EDGES = [
      ["n1", "n2", ""],
      ["n2", "n3", "Opt 1"],
      ["n3", "n4", "Yes"],
      ["n4", "n5", ""],
      ["n5", "n6", "Prio/Disc"],
      ["n2", "n7", "Opt 2"],
      ["n2", "n8", "Opt 8"],
      ["n2", "n9", "Opt 3"],
      ["n2", "n10", "Opt 4"],
      ["n10", "n11", ""],
      ["n11", "n12", "Done"],
      ["n2", "n13", "Opt 6 / EOF"],
      ["n13", "n14", "Teardown"],
      ["n14", "n15", "Yes / No"]
    ];

    let activeStage = "all";
    let selectedId = "n2";

    const svg = document.getElementById("chart");
    const stageButtons = document.getElementById("stageButtons");

    function renderButtons() {
      stageButtons.innerHTML = "";
      STAGES.forEach(s => {
        const btn = document.createElement("button");
        btn.textContent = s.label;
        btn.className = s.id === activeStage ? "active" : "";
        btn.onclick = () => {
          activeStage = s.id;
          renderButtons();
          renderChart();
        };
        stageButtons.appendChild(btn);
      });
    }

    function updateInspector(node) {
      document.getElementById("nodeStage").textContent = node.stage.toUpperCase();
      document.getElementById("nodeTitle").textContent = node.title;
      document.getElementById("nodeDesc").textContent = node.desc;
    }

    function el(tag, attrs = {}) {
      const node = document.createElementNS("http://www.w3.org/2000/svg", tag);
      for (const [k, v] of Object.entries(attrs)) node.setAttribute(k, v);
      return node;
    }

    function renderChart() {
      svg.innerHTML = "";
      const defs = el("defs");
      const marker = el("marker", {
        id: "arrow", viewBox: "0 0 10 10", refX: "8", refY: "5",
        markerWidth: "6", markerHeight: "6", orient: "auto-start-reverse"
      });
      marker.appendChild(el("path", { d: "M 0 1 L 10 5 L 0 9 z", fill: "#64748b" }));
      defs.appendChild(marker);
      svg.appendChild(defs);

      const byId = Object.fromEntries(NODES.map(n => [n.id, n]));
      const isDimmed = (n) => activeStage !== "all" && n.stage !== activeStage && n.stage !== "all";

      EDGES.forEach(([fromId, toId, label]) => {
        const a = byId[fromId], b = byId[toId];
        if (!a || !b) return;
        const x1 = a.x + a.w / 2, y1 = a.y + a.h / 2;
        const x2 = b.x + b.w / 2, y2 = b.y + b.h / 2;
        const dim = isDimmed(a) || isDimmed(b);

        svg.appendChild(el("line", {
          x1, y1, x2, y2,
          stroke: dim ? "#1e293b" : "#64748b",
          "stroke-width": "1.6",
          "marker-end": "url(#arrow)",
          opacity: dim ? "0.35" : "1"
        }));

        if (label) {
          const tx = (x1 + x2) / 2, ty = (y1 + y2) / 2 - 5;
          const t = el("text", {
            x: tx, y: ty, fill: "#94a3b8", "font-size": "11",
            "text-anchor": "middle", opacity: dim ? "0.35" : "1"
          });
          t.textContent = label;
          svg.appendChild(t);
        }
      });

      NODES.forEach(n => {
        const dim = isDimmed(n);
        const sel = n.id === selectedId;
        const g = el("g", {
          style: "cursor:pointer",
          opacity: dim ? "0.3" : "1"
        });

        const stroke = sel ? "#38bdf8" : (n.shape === "decision" ? "#f59e0b" : "#475569");
        const fill = n.shape === "decision" ? "#292111" : "#1e293b";

        if (n.shape === "terminal") {
          g.appendChild(el("rect", {
            x: n.x, y: n.y, width: n.w, height: n.h, rx: 20, ry: 20,
            fill, stroke, "stroke-width": sel ? "2.5" : "1.5"
          }));
        } else if (n.shape === "decision") {
          const cx = n.x + n.w / 2, cy = n.y + n.h / 2;
          const pts = `${cx},${n.y} ${n.x + n.w},${cy} ${cx},${n.y + n.h} ${n.x},${cy}`;
          g.appendChild(el("polygon", {
            points: pts, fill, stroke, "stroke-width": sel ? "2.5" : "1.5"
          }));
        } else if (n.shape === "io") {
          const shift = 12;
          const pts = `${n.x + shift},${n.y} ${n.x + n.w},${n.y} ${n.x + n.w - shift},${n.y + n.h} ${n.x},${n.y + n.h}`;
          g.appendChild(el("polygon", {
            points: pts, fill, stroke, "stroke-width": sel ? "2.5" : "1.5"
          }));
        } else {
          g.appendChild(el("rect", {
            x: n.x, y: n.y, width: n.w, height: n.h, rx: 6,
            fill, stroke, "stroke-width": sel ? "2.5" : "1.5"
          }));
        }

        const txt = el("text", {
          x: n.x + n.w / 2, y: n.y + n.h / 2 + 4,
          fill: "#f8fafc", "font-size": "11.5", "font-weight": "500",
          "text-anchor": "middle"
        });
        txt.textContent = n.title;
        g.appendChild(txt);

        g.onmouseenter = () => updateInspector(n);
        g.onclick = () => {
          selectedId = n.id;
          updateInspector(n);
          renderChart();
        };
        svg.appendChild(g);
      });
    }

    renderButtons();
    renderChart();
    const initial = NODES.find(n => n.id === selectedId);
    if (initial) updateInspector(initial);
  </script>
</body>
</html>
