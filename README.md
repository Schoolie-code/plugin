# Schoolie

> **Ben je student?** Deze pagina is voor je AI, dus jij hoeft hier niets te doen. Ga terug naar [Mijn Schoolie](https://mijn.schoolie.nl/mijn/koppelen): daar staat stap voor stap hoe je Schoolie koppelt.

De plug-in van [Schoolie](https://schoolie.nl) voor Codex, Claude Code en Antigravity: de koppeling met Schoolie en de skills "hoi Schoolie" en "Meld een probleem". Je hebt een account van Schoolie nodig. De uitleg voor studenten staat op [Mijn Schoolie](https://mijn.schoolie.nl/mijn/koppelen). Vroeg een student je zijn leeromgeving te leren lezen? Volg dan [leeromgeving.md](leeromgeving.md).

## Voor de AI: Schoolie klaarzetten

Een student vroeg je Schoolie klaar te zetten. Doe dit zelf, zonder de student iets te laten typen. Praat met de student in gewone, korte taal, zonder technische termen, en laat de opdrachten niet zien. **Log niet zelf in** (geen `mcp login`): dat doet de student met de knop van de app, op de manier die Mijn Schoolie uitlegt. Vraag niet om toegang tot mappen met inloggegevens.

Stuur de student niet naar deze pagina: lees hem zelf en volg de stappen hieronder voor de app waarin je werkt.

### Kun je hier geen opdrachten uitvoeren?

Dan zit de student waarschijnlijk in een gewone chat, zoals ChatGPT, Claude of Gemini in de browser of op de telefoon. Daar kun je Schoolie niet installeren. Doe niet alsof het gelukt is en geef de student geen opdrachten om zelf te typen. Zeg: "In deze chat kan ik Schoolie niet voor je klaarzetten. Dat kan wel in de app op je computer: Codex (in de ChatGPT-app, ook gratis), Claude Code (in de Claude-app, met Pro of Max) of Antigravity. Plak de zin daar. De stappen staan op https://mijn.schoolie.nl/mijn/koppelen. Wil je Schoolie juist in de chat of op je telefoon? Kijk dan op https://mijn.schoolie.nl/mijn/chatapps."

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
