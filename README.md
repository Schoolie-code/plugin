# Schoolie

De plug-in van [Schoolie](https://schoolie.nl) voor Codex en Claude Code: de koppeling met Schoolie en de skills "hoi Schoolie" en "Meld een probleem". Je hebt een account van Schoolie nodig. De uitleg voor studenten staat op [Mijn Schoolie](https://api.schoolie.nl/mijn/koppelen).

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
