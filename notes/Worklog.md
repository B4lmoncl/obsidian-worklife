---
cssclasses:
  - worklog-page
---

`BUTTON[wl-clockin]` `BUTTON[wl-clockout]`

```meta-bind-button
label: ▶ Einstempeln
style: primary
id: wl-clockin
hidden: true
actions:
  - type: command
    command: templater-obsidian:Templates/Worklog/clockin.md
```

```meta-bind-button
label: ⏸ Ausstempeln
style: default
id: wl-clockout
hidden: true
actions:
  - type: command
    command: templater-obsidian:Templates/Worklog/clockout.md
```

```dataviewjs
const { Modal, Setting } = require("obsidian");
const DateTime = dv.luxon.DateTime;

const dataPages = dv.pages().where(p => p["worklog-data"] === true);

const toDT = v => {
  if (v == null) return null;
  if (Array.isArray(v)) v = v[0];
  if (typeof v?.toFormat === "function") return v;
  const dt = DateTime.fromISO(String(v));
  return dt.isValid ? dt : null;
};

async function getOrCreateDataFile(year) {
  const path = `_data/Worklog-${year}.md`;
  let f = app.vault.getAbstractFileByPath(path);
  if (!f) {
    const folder = app.vault.getAbstractFileByPath("_data");
    if (!folder) await app.vault.createFolder("_data");
    f = await app.vault.create(path, `---\nworklog-data: true\n---\n\n`);
  }
  return f;
}

const rows = [];
for (const p of dataPages) {
  for (const l of p.file.lists.where(x => x.clockin)) {
    const s = toDT(l.clockin);
    const e = toDT(l.clockout);
    if (!s) continue;
    const mins = e ? (e.toMillis() - s.toMillis()) / 60000 : null;
    rows.push({
      filePath: p.file.path,
      date: s.toFormat("yyyy-MM-dd"),
      week: s.toFormat("kkkk-'W'WW"),
      month: s.toFormat("yyyy-MM"),
      startISO: s.toFormat("yyyy-MM-dd'T'HH:mm"),
      endISO: e ? e.toFormat("yyyy-MM-dd'T'HH:mm") : "",
      start: s.toFormat("HH:mm"),
      end: e ? e.toFormat("HH:mm") : null,
      mins
    });
  }
}

const fmt = m => {
  if (m == null) return "läuft…";
  const h = Math.floor(m/60), min = Math.round(m%60);
  return `${h}h ${String(min).padStart(2,"0")}m`;
};

const today = DateTime.now().toFormat("yyyy-MM-dd");
const thisWeek = DateTime.now().toFormat("kkkk-'W'WW");
const thisMonth = DateTime.now().toFormat("yyyy-MM");

const sumWhere = pred => rows.filter(r => r.mins != null && pred(r)).reduce((a,r) => a + r.mins, 0);
const todayMins = sumWhere(r => r.date === today);
const weekMins = sumWhere(r => r.week === thisWeek);
const monthMins = sumWhere(r => r.month === thisMonth);

let runningStart = null;
for (const p of dataPages) {
  for (const l of p.file.lists.where(x => x.clockin && !x.clockout)) {
    const s = toDT(l.clockin);
    if (s) runningStart = s;
  }
}

const hero = dv.el("div", "", { cls: "worklog-hero" + (runningStart ? " running" : "") });
hero.innerHTML = `
  <span class="worklog-hero-pause">⏸</span>
  <div>
    <div class="worklog-hero-label">Heute</div>
    <div class="worklog-hero-value" id="worklog-today-value">${fmt(todayMins)}</div>
  </div>
  <div class="worklog-hero-date">
    ${DateTime.now().setLocale("de").toFormat("cccc")}<br>
    ${DateTime.now().setLocale("de").toFormat("d. LLLL yyyy")}
  </div>
`;

const stats = dv.el("div", "", { cls: "worklog-stats" });
stats.innerHTML = `
  <div class="worklog-card">
    <div class="worklog-stat-label">Diese Woche</div>
    <div class="worklog-stat-value" id="worklog-week-value">${fmt(weekMins)}</div>
  </div>
  <div class="worklog-card">
    <div class="worklog-stat-label">Dieser Monat</div>
    <div class="worklog-stat-value" id="worklog-month-value">${fmt(monthMins)}</div>
  </div>
`;

if (runningStart) {
  const todayEl = hero.querySelector("#worklog-today-value");
  const weekEl = stats.querySelector("#worklog-week-value");
  const monthEl = stats.querySelector("#worklog-month-value");
  const baseToday = todayMins;
  const baseWeek = weekMins;
  const baseMonth = monthMins;
  const tick = () => {
    const live = (DateTime.now().toMillis() - runningStart.toMillis()) / 60000;
    if (todayEl) todayEl.textContent = fmt(baseToday + live);
    if (weekEl) weekEl.textContent = fmt(baseWeek + live);
    if (monthEl) monthEl.textContent = fmt(baseMonth + live);
  };
  tick();
  const intervalId = setInterval(tick, 30000);
  if (typeof this !== "undefined" && this.register) {
    this.register(() => clearInterval(intervalId));
  }
}

dv.el("div", "", { cls: "worklog-divider" });

async function editEntry(filePath, startISO, endISO) {
  return new Promise(resolve => {
    const modal = new Modal(app);
    modal.titleEl.setText("Eintrag bearbeiten");
    let s = startISO, e = endISO;
    new Setting(modal.contentEl)
      .setName("Start")
      .addText(t => {
        t.inputEl.value = s;
        t.setPlaceholder("YYYY-MM-DDTHH:mm");
        t.onChange(v => s = v);
      });
    new Setting(modal.contentEl)
      .setName("Ende")
      .addText(t => {
        t.inputEl.value = e;
        t.setPlaceholder("YYYY-MM-DDTHH:mm");
        t.onChange(v => e = v);
      });
    new Setting(modal.contentEl)
      .addButton(b => b.setButtonText("Speichern").setCta().onClick(async () => {
        const nowTs = DateTime.now().toFormat("yyyy-MM-dd'T'HH:mm");
        const oldFile = app.vault.getAbstractFileByPath(filePath);
        const oldContent = await app.vault.read(oldFile);
        const oldLines = oldContent.split("\n");
        const idx = oldLines.findIndex(l => l.includes("clockin:: " + startISO));
        if (idx >= 0) {
          const createdMatch = oldLines[idx].match(/\[created:: ([^\]]*)\]/);
          const created = createdMatch ? createdMatch[1] : nowTs;
          const newYear = s.substring(0, 4);
          const oldYear = startISO.substring(0, 4);
          const newLine = "- [clockin:: " + s + "] [clockout:: " + e + "] [created:: " + created + "] [modified:: " + nowTs + "]";
          if (newYear !== oldYear) {
            oldLines.splice(idx, 1);
            await app.vault.modify(oldFile, oldLines.join("\n"));
            const newFile = await getOrCreateDataFile(newYear);
            const newContent = await app.vault.read(newFile);
            await app.vault.modify(newFile, newContent.trimEnd() + "\n" + newLine + "\n");
          } else {
            oldLines[idx] = newLine;
            await app.vault.modify(oldFile, oldLines.join("\n"));
          }
          app.metadataCache.trigger("dataview:refresh-views");
        }
        modal.close();
        resolve();
      }))
      .addButton(b => b.setButtonText("Abbrechen").onClick(() => { modal.close(); resolve(); }));
    modal.open();
  });
}

async function deleteEntry(filePath, startISO) {
  return new Promise(resolve => {
    const modal = new Modal(app);
    modal.titleEl.setText("Eintrag löschen?");
    modal.contentEl.createEl("p", { text: "Dieser Eintrag wird unwiderruflich gelöscht." });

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
      const f = app.vault.getAbstractFileByPath(filePath);
      const content = await app.vault.read(f);
      const lines = content.split("\n");
      const idx = lines.findIndex(l => l.includes("clockin:: " + startISO));
      if (idx >= 0) {
        lines.splice(idx, 1);
        await app.vault.modify(f, lines.join("\n"));
        app.metadataCache.trigger("dataview:refresh-views");
      }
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

async function addEntry() {
  return new Promise(resolve => {
    const modal = new Modal(app);
    modal.titleEl.setText("Neuer Eintrag");
    const nowISO = DateTime.now().toFormat("yyyy-MM-dd'T'HH:mm");
    let s = nowISO, e = nowISO;
    new Setting(modal.contentEl)
      .setName("Start")
      .addText(t => {
        t.inputEl.value = s;
        t.setPlaceholder("YYYY-MM-DDTHH:mm");
        t.onChange(v => s = v);
      });
    new Setting(modal.contentEl)
      .setName("Ende")
      .addText(t => {
        t.inputEl.value = e;
        t.setPlaceholder("YYYY-MM-DDTHH:mm");
        t.onChange(v => e = v);
      });
    new Setting(modal.contentEl)
      .addButton(b => b.setButtonText("Hinzufügen").setCta().onClick(async () => {
        const nowTs = DateTime.now().toFormat("yyyy-MM-dd'T'HH:mm");
        const year = s.substring(0, 4);
        const f = await getOrCreateDataFile(year);
        const content = await app.vault.read(f);
        const newLine = "- [clockin:: " + s + "] [clockout:: " + e + "] [created:: " + nowTs + "] [modified:: " + nowTs + "]";
        await app.vault.modify(f, content.trimEnd() + "\n" + newLine + "\n");
        app.metadataCache.trigger("dataview:refresh-views");
        modal.close();
        resolve();
      }))
      .addButton(b => b.setButtonText("Abbrechen").onClick(() => { modal.close(); resolve(); }));
    modal.open();
  });
}

const sorted = rows.sort((a,b) => a.startISO.localeCompare(b.startISO));

dv.el("div", "Sessions", { cls: "worklog-section-heading" });

const addBtnWrap = dv.el("div", "", { cls: "worklog-add-wrap" });
const addBtn = addBtnWrap.createEl("button", { text: "➕ Neuer Eintrag" });
addBtn.className = "worklog-add-btn";
addBtn.addEventListener("click", () => addEntry());

const tableWrap = dv.el("div", "", { cls: "worklog-card" });
const tbl = document.createElement("table");
tbl.className = "worklog-table";
tbl.innerHTML = `
  <thead>
    <tr><th>Datum</th><th>Start</th><th>Ende</th><th>Dauer</th><th></th></tr>
  </thead>
`;
const tbody = document.createElement("tbody");

if (sorted.length === 0) {
  const tr = document.createElement("tr");
  const td = document.createElement("td");
  td.colSpan = 5;
  td.style.textAlign = "center";
  td.style.color = "var(--text-muted)";
  td.style.padding = "20px";
  td.textContent = "Keine Einträge";
  tr.appendChild(td);
  tbody.appendChild(tr);
}

for (const r of sorted) {
  const tr = document.createElement("tr");
  tr.innerHTML = `
    <td>${r.date}</td>
    <td>${r.start}</td>
    <td>${r.end ?? "—"}</td>
    <td class="duration ${r.mins == null ? "running" : ""}">${fmt(r.mins)}</td>
  `;
  const actionTd = document.createElement("td");
  actionTd.className = "worklog-actions";

  const editBtn = document.createElement("button");
  editBtn.textContent = "✏";
  editBtn.title = "Bearbeiten";
  editBtn.onclick = () => editEntry(r.filePath, r.startISO, r.endISO);

  const delBtnEl = document.createElement("button");
  delBtnEl.textContent = "🗑";
  delBtnEl.title = "Löschen";
  delBtnEl.onclick = () => deleteEntry(r.filePath, r.startISO);

  actionTd.appendChild(editBtn);
  actionTd.appendChild(delBtnEl);
  tr.appendChild(actionTd);
  tbody.appendChild(tr);
}
tbl.appendChild(tbody);
tableWrap.appendChild(tbl);

dv.el("div", "", { cls: "worklog-divider" });

const done = rows.filter(r => r.mins != null);

const sumBy = (key) => {
  const acc = {};
  for (const r of done) acc[r[key]] = (acc[r[key]] || 0) + r.mins;
  return Object.entries(acc).sort((a,b) => b[0].localeCompare(a[0]));
};

const buildTable = (headers, data) => {
  let html = `<table class="worklog-table"><thead><tr>`;
  for (const h of headers) html += `<th>${h}</th>`;
  html += `</tr></thead><tbody>`;
  for (const row of data) {
    html += `<tr>`;
    for (let i = 0; i < row.length; i++) {
      html += `<td${i === 1 ? ' class="duration"' : ''}>${row[i]}</td>`;
    }
    html += `</tr>`;
  }
  html += `</tbody></table>`;
  return html;
};

const histWrap = dv.el("div", "", { cls: "worklog-card worklog-history" });
histWrap.innerHTML = `
  <details>
    <summary>Historie anzeigen</summary>
    <div>
      <div class="worklog-stat-label">Pro Tag</div>
      ${buildTable(["Tag","Summe"], sumBy("date").map(([k,v]) => [k, fmt(v)]))}
      <div class="worklog-stat-label">Pro Woche</div>
      ${buildTable(["Woche","Summe"], sumBy("week").map(([k,v]) => [k, fmt(v)]))}
      <div class="worklog-stat-label">Pro Monat</div>
      ${buildTable(["Monat","Summe"], sumBy("month").map(([k,v]) => [k, fmt(v)]))}
    </div>
  </details>
`;
```
