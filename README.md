# Schoolie

De plug-in van [Schoolie](https://schoolie.nl) voor Codex, Claude Code en Antigravity: de koppeling met Schoolie en de skills "hoi Schoolie" en "Meld een probleem". Je hebt een account van Schoolie nodig. De uitleg voor studenten staat op [Mijn Schoolie](https://api.schoolie.nl/mijn/koppelen). Vroeg een student je zijn leeromgeving te leren lezen? Volg dan [leeromgeving.md](leeromgeving.md).

## Voor de AI: Schoolie klaarzetten

Een student vroeg je Schoolie klaar te zetten. Doe dit zelf, zonder de student iets te laten typen. Praat met de student in gewone, korte taal, zonder technische termen, en laat de opdrachten niet zien. **Log niet zelf in** (geen `mcp login`): dat doet de student met de knop van de app, op de manier die Mijn Schoolie uitlegt. Vraag niet om toegang tot mappen met inloggegevens.

### In Codex

1. Voer uit: `codex plugin marketplace add Schoolie-code/plugin` (staat hij er al, ga dan door).
2. Voer uit: `codex plugin add schoolie@schoolie` (staat hij er al, ga dan door).
3. Zeg: "Schoolie staat erin. Ga terug naar Mijn Schoolie en doe daar de laatste stap: inloggen."

### In Claude Code

1. Voer uit: `claude plugin marketplace add Schoolie-code/plugin` (staat hij er al, ga dan door).
2. Voer uit: `claude plugin install schoolie@schoolie --scope user`
3. Zeg: "Schoolie staat erin. Ga terug naar Mijn Schoolie en doe daar de laatste stap: inloggen."

### In Antigravity

Antigravity heeft geen marktplaats voor Schoolie. Zet de map `plugins/schoolie` uit deze repository in de map met plug-ins van Antigravity: `.gemini/config/plugins/schoolie` in de thuismap van de student. Staat die map er al, vervang hem dan. Je hebt geen `git` en geen `agy` nodig.

1. Op Windows, voer uit in PowerShell:

   ```powershell
   $z = "$env:TEMP\schoolie-plugin"; Remove-Item $z, "$z.zip" -Recurse -Force -ErrorAction SilentlyContinue
   Invoke-WebRequest https://github.com/Schoolie-code/plugin/archive/refs/heads/main.zip -OutFile "$z.zip"
   Expand-Archive "$z.zip" $z
   $d = "$HOME\.gemini\config\plugins\schoolie"; Remove-Item $d -Recurse -Force -ErrorAction SilentlyContinue
   New-Item -ItemType Directory -Force (Split-Path $d) | Out-Null
   Copy-Item "$z\plugin-main\plugins\schoolie" $d -Recurse
   ```

   Op de Mac, voer uit:

   ```sh
   rm -rf /tmp/schoolie-plugin && mkdir -p /tmp/schoolie-plugin ~/.gemini/config/plugins
   curl -fsSL https://github.com/Schoolie-code/plugin/archive/refs/heads/main.zip -o /tmp/schoolie-plugin/p.zip
   unzip -q /tmp/schoolie-plugin/p.zip -d /tmp/schoolie-plugin
   rm -rf ~/.gemini/config/plugins/schoolie && cp -R /tmp/schoolie-plugin/plugin-main/plugins/schoolie ~/.gemini/config/plugins/
   ```

2. Kijk of `plugin.json` nu in `.gemini/config/plugins/schoolie` staat.
3. Zeg: "Schoolie staat erin. Ga terug naar Mijn Schoolie en doe daar de laatste stap: inloggen."
