# Schoolie

De plug-in van [Schoolie](https://schoolie.nl) voor Codex en Claude Code: de koppeling met Schoolie en de skills "hoi Schoolie" en "Meld een probleem". Je hebt een account van Schoolie nodig. De uitleg voor studenten staat op [Mijn Schoolie](https://api.schoolie.nl/mijn/koppelen).

## Voor de AI: Schoolie klaarzetten

Een student vroeg je Schoolie klaar te zetten. Doe dit zelf, zonder de student iets te laten typen. Praat met de student in gewone, korte taal, zonder technische termen, en laat de opdrachten niet zien.

### In Codex

1. Voer uit: `codex plugin marketplace add Schoolie-code/plugin` (staat hij er al, ga dan door).
2. Voer uit: `codex plugin add schoolie@schoolie`
3. Voer uit: `codex mcp login schoolie`. Doe dit **buiten de sandbox** (vraag om verhoogde rechten), want in de sandbox kan de browser van de student niet opengaan. Zeg de student vooraf: "Klik op Ja, dan gaat je browser open."
   - De opdracht wacht tot de student in de browser heeft ingelogd. Geef hem minstens 10 minuten en breek hem niet af.
   - Lees de uitvoer terwijl hij loopt. Laat de inloglink (de regel die begint met `https://api.schoolie.nl/oauth/authorize`) meteen aan de student zien als link om op te klikken, voor het geval de browser niet opengaat. Zeg erbij: "Klik in je browser op Ja, koppel."
4. Is het gelukt? Zeg dan: "Klaar! Begin een nieuwe chat en typ: Hoi Schoolie."

### In Claude Code

1. Voer uit: `claude plugin marketplace add Schoolie-code/plugin` (staat hij er al, ga dan door).
2. Voer uit: `claude plugin install schoolie@schoolie --scope user`
3. Zeg: "Bijna klaar. Sluit de Claude-app en open hem opnieuw. Typ dan /mcp, kies schoolie en log in. Klik in je browser op Ja, koppel. Typ daarna: Hoi Schoolie."
