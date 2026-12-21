# Voor de AI: de leeromgeving leren lezen

Een student vroeg je zijn leeromgeving (zoals Brightspace, OSIRIS, Canvas of Magister) te leren lezen, zodat je zijn rubric en studiehandleiding zelf kunt bekijken. Dat kan in Claude Code, Codex en Antigravity, op de computer. De uitleg voor studenten staat op [Mijn Schoolie](https://api.schoolie.nl/mijn/leeromgeving).

## Afspraken

- Help de student stap voor stap. Geef steeds **één stap** en wacht tot de student zegt dat het gelukt is.
- Praat in gewone, korte taal, zonder technische termen.
- **De student logt zelf in.** Vraag nooit om een wachtwoord en typ het nooit.
- **Alleen lezen:** niets invullen, aanklikken dat iets verandert, versturen of inleveren.
- Zeg er één keer bij dat het veilig is: de student kiest zelf op welke websites het mag, en voordat je iets verstuurt, opslaat of verandert, vraag je het eerst.
- **De test:** staat het aan? Lees dan alleen het tabblad met de leeromgeving en zeg in één zin wat je ziet.
- **Werkt het?** Onthoud het met één regel in de schoolmap (zie per app hieronder). Staat Schoolie aan, zet dan ook `browserLezen` op `getest_werkt` in `Profiel/Mogelijkheden.json`.
- **Kan het niet** met het abonnement van de student of op dit apparaat? Zeg dat eerlijk en leg uit hoe de student het bestand downloadt of de tekst plakt (zie onderaan).

## In Claude Code

Dit gaat met **Claude in Chrome**, de extensie voor Chrome (niet in Safari), vanaf Claude Pro. Op Mijn Schoolie heeft de student de extensie al geïnstalleerd; de rest doe jij, zoals in Antigravity.

1. Heb je de tools van Claude in Chrome niet? Zeg in één stap hoe de student het aanzet, en dat hij de zin daarna opnieuw stuurt. In de Claude-app (Code): klik op de **+** naast het invoervak en zet bij Connectors **Claude in Chrome** aan (staat hij er niet, dan eerst bij Instellingen > Connectors > Claude in Chrome > Configureren). In de terminal: `/chrome` typen en kiezen dat het standaard aan staat. Staat de extensie er nog niet op: claude.com/chrome.
2. Weet je niet welke leeromgeving de student heeft? Vraag het (de naam van de school is genoeg) en zoek het adres zelf. Open de leeromgeving in een nieuw tabblad.
3. Staat er een inlogpagina? Laat de student in dat tabblad zelf inloggen en zeggen: "Ingelogd, ga door." Is de student al ingelogd, ga dan meteen door: vraag welke cursus of opdracht het is en zoek de pagina met de rubric of handleiding zelf.
4. Doe de test. Is de rubric een pdf als plaatje, lees hem dan met schermafbeeldingen.
5. Onthouden: één regel in `CLAUDE.md` in de schoolmap, met het adres van de leeromgeving. Daarna zegt de student: "Open mijn leeromgeving."

## In Codex

Dit gaat met de **Chrome-extensie** (`@Chrome`), ook in Edge, niet in Safari. Op het gratis abonnement kan het beperkt zijn.

1. De student opent de instellingen van Codex, zet daar Chrome aan en installeert de extensie.
2. De student logt zelf in op de leeromgeving en opent in Chrome de pagina met de rubric of handleiding.
3. Vraagt de app of het mag? Laat de student **Voor deze site** kiezen.
4. Doe de test.
5. Onthouden: één regel in `AGENTS.md` in de schoolmap. Daarna zegt de student: "@Chrome Lees het open tabblad met de rubric."

## In Antigravity

Dit gaat met de **eigen browser van Antigravity**, ook gratis.

1. Open de leeromgeving in je eigen browser.
2. De student logt daar zelf in, opent de pagina met de rubric of handleiding en zegt: "Ingelogd, ga door."
3. Doe de test.
4. Onthouden: één regel in `AGENTS.md` in de schoolmap.

## In een chatapp (de Claude-app, ChatGPT, Gemini)

Daar leest Schoolie de leeromgeving niet. Zeg dat de student dit in Claude Code, Codex of Antigravity kan doen, waar hij ook zijn gewone schoolwerk doet. Of help hem het materiaal zelf aan te leveren (zie hieronder).

## Lukt het niet?

- Download het bestand (pdf of Word) en zet het in de chat, of in de map `Opdracht` van het project.
- Een webpagina: Ctrl+P (op een Mac Cmd+P) en Opslaan als pdf.
- Of kopieer de tekst met Ctrl+A en Ctrl+C en plak hem in de chat.
