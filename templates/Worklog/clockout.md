<%*
const now = window.moment();
const year = now.format("YYYY");
const ts = now.format("YYYY-MM-DDTHH:mm");
const dataPath = `_data/Worklog-${year}.md`;

const file = app.vault.getAbstractFileByPath(dataPath);
if (!file) {
  new Notice("Keine Daten-Datei für dieses Jahr.");
} else {
  const content = await app.vault.read(file);
  const lines = content.split("\n");
  const idx = lines.findIndex(l => l.includes("[clockout:: ]"));
  if (idx < 0) {
    new Notice("Kein offener Eintrag.");
  } else {
    lines[idx] = lines[idx]
      .replace("[clockout:: ]", `[clockout:: ${ts}]`)
      .replace(/\[modified:: [^\]]*\]/, `[modified:: ${ts}]`);
    await app.vault.modify(file, lines.join("\n"));
    new Notice("Ausgestempelt: " + ts);
  }
}
-%>
