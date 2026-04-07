---
cssclasses:
  - dashboard-page
---

`BUTTON[db-quick-task]` `BUTTON[db-quick-note]` `BUTTON[db-new-concept]` `BUTTON[db-new-ts]`

```meta-bind-button
label: ✅ Quick Task
style: primary
id: db-quick-task
hidden: true
actions:
  - type: command
    command: quickadd:choice:Quick Task
```

```meta-bind-button
label: 📝 Quick Note
style: default
id: db-quick-note
hidden: true
actions:
  - type: command
    command: quickadd:choice:Quick Note
```

```meta-bind-button
label: 📚 Lernnotiz
style: default
id: db-new-concept
hidden: true
actions:
  - type: command
    command: quickadd:choice:Neue Lernnotiz
```

```meta-bind-button
label: 🔧 Troubleshooting
style: default
id: db-new-ts
hidden: true
actions:
  - type: command
    command: quickadd:choice:Neue Troubleshooting-Notiz
```

```dataviewjs
const { Modal, Setting } = require("obsidian");
const DateTime = dv.luxon.DateTime;

const allTasks = dv.pages().file.tasks.where(t => t.tags.includes("#task"));

const today = DateTime.now().startOf("day");
const tomorrow = today.plus({ days: 1 });
const weekStart = today.startOf("week");
const weekEnd = today.endOf("week");

const getDue = t => {
  if (!t.due) return null;
  const dt = typeof t.due.toMillis === "function" ? t.due : DateTime.fromISO(String(t.due));
  return dt.isValid ? dt : null;
};
const getPriority = t => {
  if (t.text.includes("⏫")) return 1;
  if (t.text.includes("🔼")) return 2;
  if (t.text.includes("🔽")) return 4;
  return 3;
};
const getCleanText = t => t.text
  .replace(/[📅⏳🛫➕✅❌] ?\d{4}-\d{2}-\d{2}/g, "")
  .replace(/🔁 ?[^📅⏳🛫➕✅❌#]*/g, "")
  .replace(/[⏫🔼🔽⏬]/g, "")
  .replace(/#task/g, "")
  .trim();

const openTasks = allTasks.where(t => !t.completed);
const doneTasks = allTasks.where(t => t.completed);

const todayTasks = openTasks.where(t => {
  const d = getDue(t);
  return d && d <= tomorrow;
}).array();

const weekOpen = openTasks.where(t => {
  const d = getDue(t);
  return d && d >= weekStart && d <= weekEnd;
}).array();
const weekDone = doneTasks.where(t => {
  const d = t.completion;
  if (!d) return false;
  const dt = typeof d.toMillis === "function" ? d : DateTime.fromISO(String(d));
  return dt.isValid && dt >= weekStart && dt <= weekEnd;
}).array();
const weekTotal = weekOpen.length + weekDone.length;
const weekPct = weekTotal > 0 ? Math.round((weekDone.length / weekTotal) * 100) : 0;

const overdueCount = openTasks.where(t => {
  const d = getDue(t);
  return d && d < today;
}).array().length;
const openCount = openTasks.array().length;
const weekCount = weekOpen.length + weekDone.length;

// === HERO ===
const hero = dv.el("div", "", { cls: "dashboard-hero" });
hero.innerHTML = `
  <div class="dashboard-hero-left">
    <div class="dashboard-hero-label">Heute offen</div>
    <div class="dashboard-hero-value">${todayTasks.length}</div>
    <div class="dashboard-hero-sub">${todayTasks.length === 1 ? "Task" : "Tasks"} fällig oder überfällig</div>
  </div>
  <div class="dashboard-hero-right">
    <div class="dashboard-hero-label">Diese Woche</div>
    <div class="dashboard-progress-track">
      <div class="dashboard-progress-fill" style="width:${weekPct}%"></div>
    </div>
    <div class="dashboard-hero-sub">${weekDone.length} von ${weekTotal} erledigt · ${weekPct}%</div>
  </div>
`;

// === STATS ===
const stats = dv.el("div", "", { cls: "dashboard-stats" });
stats.innerHTML = `
  <div class="dashboard-card dashboard-stat ${overdueCount > 0 ? 'dashboard-stat-warn' : ''}">
    <div class="dashboard-stat-label">Überfällig</div>
    <div class="dashboard-stat-value">${overdueCount}</div>
  </div>
  <div class="dashboard-card dashboard-stat">
    <div class="dashboard-stat-label">Offen Total</div>
    <div class="dashboard-stat-value">${openCount}</div>
  </div>
  <div class="dashboard-card dashboard-stat">
    <div class="dashboard-stat-label">Woche</div>
    <div class="dashboard-stat-value">${weekCount}</div>
  </div>
`;

dv.el("div", "", { cls: "dashboard-divider" });

// === TASK ACTIONS ===
async function toggleTask(task) {
  const file = app.vault.getAbstractFileByPath(task.path);
  const content = await app.vault.read(file);
  const lines = content.split("\n");
  const line = lines[task.line];
  if (!line) return;
  const nowDate = DateTime.now().toFormat("yyyy-MM-dd");
  let newLine;
  if (task.completed) {
    newLine = line.replace(/- \[x\]/i, "- [ ]").replace(/ ?✅ ?\d{4}-\d{2}-\d{2}/g, "");
  } else {
    newLine = line.replace(/- \[ \]/, "- [x]");
    if (!newLine.includes("✅")) newLine += ` ✅ ${nowDate}`;
  }
  lines[task.line] = newLine;
  await app.vault.modify(file, lines.join("\n"));
  app.metadataCache.trigger("dataview:refresh-views");
}

async function editTaskModal(task) {
  return new Promise(resolve => {
    const modal = new Modal(app);
    modal.titleEl.setText("Task bearbeiten");
    let textVal = getCleanText(task);
    let dueVal = (() => {
      const d = getDue(task);
      return d ? d.toFormat("yyyy-MM-dd") : "";
    })();
    let prioVal = (() => {
      if (task.text.includes("⏫")) return "⏫";
      if (task.text.includes("🔼")) return "🔼";
      if (task.text.includes("🔽")) return "🔽";
      return "";
    })();

    new Setting(modal.contentEl).setName("Text").addText(t => {
      t.inputEl.value = textVal;
      t.inputEl.style.width = "100%";
      t.onChange(v => textVal = v);
    });
    new Setting(modal.contentEl).setName("Fällig (YYYY-MM-DD)").addText(t => {
      t.inputEl.value = dueVal;
      t.setPlaceholder("leer = kein Datum");
      t.onChange(v => dueVal = v);
    });
    new Setting(modal.contentEl).setName("Priorität").addDropdown(d => {
      d.addOption("", "Keine");
      d.addOption("⏫", "Hoch");
      d.addOption("🔼", "Mittel");
      d.addOption("🔽", "Niedrig");
      d.setValue(prioVal);
      d.onChange(v => prioVal = v);
    });

    new Setting(modal.contentEl)
      .addButton(b => b.setButtonText("Speichern").setCta().onClick(async () => {
        const file = app.vault.getAbstractFileByPath(task.path);
        const content = await app.vault.read(file);
        const lines = content.split("\n");
        const indent = lines[task.line].match(/^(\s*)/)[1];
        const checkbox = task.completed ? "[x]" : "[ ]";
        let newLine = `${indent}- ${checkbox} ${textVal}`;
        if (prioVal) newLine += ` ${prioVal}`;
        if (dueVal) newLine += ` 📅 ${dueVal}`;
        newLine += " #task";
        lines[task.line] = newLine;
        await app.vault.modify(file, lines.join("\n"));
        app.metadataCache.trigger("dataview:refresh-views");
        modal.close();
        resolve();
      }))
      .addButton(b => b.setButtonText("Abbrechen").onClick(() => { modal.close(); resolve(); }));
    modal.open();
  });
}

async function deleteTask(task) {
  return new Promise(resolve => {
    const modal = new Modal(app);
    modal.titleEl.setText("Task löschen?");
    modal.contentEl.createEl("p", { text: getCleanText(task) });

    const btnRow = modal.contentEl.createDiv();
    btnRow.style.display = "flex";
    btnRow.style.justifyContent = "flex-end";
    btnRow.style.gap = "8px";
    btnRow.style.marginTop = "16px";

    const delBtn = btnRow.createEl("button", { text: "Löschen" });
    delBtn.style.background = "var(--text-error)";
    delBtn.style.color = "white";
    delBtn.style.padding = "8px 16px";
    delBtn.style.borderRadius = "6px";
    delBtn.style.border = "none";
    delBtn.style.cursor = "pointer";
    delBtn.addEventListener("click", async () => {
      const file = app.vault.getAbstractFileByPath(task.path);
      const content = await app.vault.read(file);
      const lines = content.split("\n");
      lines.splice(task.line, 1);
      await app.vault.modify(file, lines.join("\n"));
      app.metadataCache.trigger("dataview:refresh-views");
      modal.close();
      resolve();
    });

    const cancelBtn = btnRow.createEl("button", { text: "Abbrechen" });
    cancelBtn.style.padding = "8px 16px";
    cancelBtn.style.borderRadius = "6px";
    cancelBtn.style.cursor = "pointer";
    cancelBtn.addEventListener("click", () => { modal.close(); resolve(); });

    modal.open();
  });
}

// === TASK ROW BUILDER ===
function buildTaskRow(task) {
  const tr = document.createElement("tr");
  const due = getDue(task);
  const isOverdue = due && due < today && !task.completed;
  const isToday = due && due >= today && due < tomorrow;

  const cbTd = document.createElement("td");
  cbTd.className = "dashboard-task-cb";
  const cb = document.createElement("input");
  cb.type = "checkbox";
  cb.checked = task.completed;
  cb.onchange = () => toggleTask(task);
  cbTd.appendChild(cb);

  const textTd = document.createElement("td");
  textTd.className = "dashboard-task-text";
  const prio = getPriority(task);
  const prioMark = prio === 1 ? '<span class="dashboard-prio-high">●</span> ' : prio === 2 ? '<span class="dashboard-prio-mid">●</span> ' : '';
  textTd.innerHTML = `${prioMark}<span class="${task.completed ? 'dashboard-task-done' : ''}">${getCleanText(task)}</span>`;

  const srcSmall = document.createElement("div");
  srcSmall.className = "dashboard-task-source";
  const fileName = task.path.split("/").pop().replace(".md", "");
  srcSmall.textContent = `↳ ${fileName}`;
  textTd.appendChild(srcSmall);

  const dueTd = document.createElement("td");
  dueTd.className = "dashboard-task-due";
  if (due) {
    const diff = Math.round(due.diff(today, "days").days);
    let label;
    if (diff < 0) label = `${Math.abs(diff)}d überfällig`;
    else if (diff === 0) label = "heute";
    else if (diff === 1) label = "morgen";
    else label = `in ${diff}d`;
    dueTd.innerHTML = `<span class="${isOverdue ? 'dashboard-due-overdue' : isToday ? 'dashboard-due-today' : ''}">${label}</span>`;
  } else {
    dueTd.innerHTML = '<span class="dashboard-due-none">—</span>';
  }

  const actTd = document.createElement("td");
  actTd.className = "dashboard-task-actions";
  const edit = document.createElement("button");
  edit.textContent = "✏";
  edit.title = "Bearbeiten";
  edit.onclick = () => editTaskModal(task);
  const del = document.createElement("button");
  del.textContent = "🗑";
  del.title = "Löschen";
  del.onclick = () => deleteTask(task);
  actTd.appendChild(edit);
  actTd.appendChild(del);

  tr.appendChild(cbTd);
  tr.appendChild(textTd);
  tr.appendChild(dueTd);
  tr.appendChild(actTd);

  if (isOverdue) tr.classList.add("dashboard-task-row-overdue");
  if (isToday) tr.classList.add("dashboard-task-row-today");

  return tr;
}

function buildTaskTable(tasks, emptyText) {
  const wrap = dv.el("div", "", { cls: "dashboard-card" });
  const tbl = document.createElement("table");
  tbl.className = "dashboard-task-table";
  const tbody = document.createElement("tbody");
  if (tasks.length === 0) {
    const tr = document.createElement("tr");
    const td = document.createElement("td");
    td.colSpan = 4;
    td.style.textAlign = "center";
    td.style.padding = "20px";
    td.style.color = "var(--text-muted)";
    td.textContent = emptyText;
    tr.appendChild(td);
    tbody.appendChild(tr);
  } else {
    tasks
      .sort((a, b) => {
        const da = getDue(a), db = getDue(b);
        if (!da && !db) return getPriority(a) - getPriority(b);
        if (!da) return 1;
        if (!db) return -1;
        return da.toMillis() - db.toMillis();
      })
      .forEach(t => tbody.appendChild(buildTaskRow(t)));
  }
  tbl.appendChild(tbody);
  wrap.appendChild(tbl);
}

// === SECTIONS ===
dv.el("div", "Heute & Überfällig", { cls: "dashboard-section-heading" });
buildTaskTable(todayTasks, "🎉 Nichts zu tun");

const upcomingThisWeek = openTasks.where(t => {
  const d = getDue(t);
  return d && d >= tomorrow && d <= weekEnd;
}).array();
dv.el("div", "Diese Woche", { cls: "dashboard-section-heading" });
buildTaskTable(upcomingThisWeek, "Keine weiteren Tasks diese Woche");

const noDate = openTasks.where(t => !getDue(t)).array().slice(0, 10);
dv.el("div", "Ohne Datum", { cls: "dashboard-section-heading" });
buildTaskTable(noDate, "Alle offenen Tasks haben ein Datum");

dv.el("div", "", { cls: "dashboard-divider" });

// === KNOWLEDGE BROWSER ===
dv.el("div", "Wissensbasis", { cls: "dashboard-section-heading" });

const knowledgePages = dv.pages('"03 Knowledge"').where(p => p.file.folder !== "");

const domains = {};
for (const p of knowledgePages) {
  const parts = p.file.folder.split("/");
  if (parts[0] !== "03 Knowledge") continue;
  const domain = parts[1] || "Sonstige";
  if (!domains[domain]) {
    domains[domain] = { concepts: 0, troubleshooting: 0, recent: null };
  }
  if (p.type === "concept") domains[domain].concepts++;
  else if (p.type === "troubleshooting") domains[domain].troubleshooting++;
  const mod = p.modified || p.file.mtime;
  const modDt = mod && typeof mod.toMillis === "function" ? mod : (mod ? DateTime.fromISO(String(mod)) : null);
  if (modDt && modDt.isValid) {
    if (!domains[domain].recent || modDt > domains[domain].recent.dt) {
      domains[domain].recent = { dt: modDt, page: p };
    }
  }
}

const domainIcons = {
  "Fortinet": "🔥",
  "Networking": "🌐",
  "Linux": "🐧",
  "Switching": "🔀",
  "Routing": "🛣",
  "Sonstige": "📦"
};

const grid = dv.el("div", "", { cls: "dashboard-knowledge-grid" });
const domainKeys = Object.keys(domains).sort();

if (domainKeys.length === 0) {
  grid.innerHTML = `<div class="dashboard-card" style="grid-column: 1/-1; text-align:center; padding:24px; color:var(--text-muted);">
    Noch keine Wissensnotizen unter <code>03 Knowledge/</code>
  </div>`;
} else {
  for (const dKey of domainKeys) {
    const d = domains[dKey];
    const total = d.concepts + d.troubleshooting;
    const icon = domainIcons[dKey] || "📁";
    const folderPath = `03 Knowledge/${dKey}`;
    const card = document.createElement("div");
    card.className = "dashboard-card dashboard-knowledge-card";
    card.innerHTML = `
      <div class="dashboard-knowledge-icon">${icon}</div>
      <div class="dashboard-knowledge-name">${dKey}</div>
      <div class="dashboard-knowledge-counts">
        <span class="dashboard-knowledge-count-concept">${d.concepts} Konzepte</span>
        <span class="dashboard-knowledge-count-ts">${d.troubleshooting} TS</span>
      </div>
      <div class="dashboard-knowledge-total">${total} Notizen gesamt</div>
    `;
    card.style.cursor = "pointer";
    card.onclick = () => app.workspace.openLinkText(folderPath, "", false);
    grid.appendChild(card);
  }
}

// === RECENT ACTIVITY ===
const recentNotes = knowledgePages
  .where(p => p.type === "concept" || p.type === "troubleshooting")
  .array()
  .map(p => {
    const mod = p.modified || p.file.mtime;
    const dt = mod && typeof mod.toMillis === "function" ? mod : (mod ? DateTime.fromISO(String(mod)) : null);
    return { page: p, dt };
  })
  .filter(x => x.dt && x.dt.isValid)
  .sort((a, b) => b.dt.toMillis() - a.dt.toMillis())
  .slice(0, 5);

if (recentNotes.length > 0) {
  dv.el("div", "Zuletzt geändert", { cls: "dashboard-section-heading" });
  const recentWrap = dv.el("div", "", { cls: "dashboard-card" });
  const list = document.createElement("div");
  list.className = "dashboard-recent-list";
  for (const r of recentNotes) {
    const row = document.createElement("div");
    row.className = "dashboard-recent-row";
    const icon = r.page.type === "troubleshooting" ? "🔧" : "📚";
    const name = r.page.file.name;
    const ago = Math.round(DateTime.now().diff(r.dt, "days").days);
    const agoLabel = ago === 0 ? "heute" : ago === 1 ? "gestern" : `vor ${ago}d`;
    row.innerHTML = `
      <span class="dashboard-recent-icon">${icon}</span>
      <span class="dashboard-recent-name">${name}</span>
      <span class="dashboard-recent-ago">${agoLabel}</span>
    `;
    row.style.cursor = "pointer";
    row.onclick = () => app.workspace.openLinkText(r.page.file.path, "", false);
    list.appendChild(row);
  }
  recentWrap.appendChild(list);
}
```
