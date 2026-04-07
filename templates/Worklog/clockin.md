<%*
const now = window.moment();
const year = now.format("YYYY");
const ts = now.format("YYYY-MM-DDTHH:mm");
const dataPath = `_data/Worklog-${year}.md`;

let file = app.vault.getAbstractFileByPath(dataPath);
if (!file) {
  const folder = app.vault.getAbstractFileByPath("_data");
  if (!folder) await app.vault.createFolder("_data");
  file = await app.vault.create(dataPath, `---\nworklog-data: true\n---\n\n`);
}

const content = await app.vault.read(file);
const line = `- [clockin:: ${ts}] [clockout:: ] [created:: ${ts}] [modified:: ${ts}]`;
await app.vault.modify(file, content.trimEnd() + "\n" + line + "\n");
new Notice("Eingestempelt: " + ts);
-%>
