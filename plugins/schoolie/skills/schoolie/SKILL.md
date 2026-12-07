---
name: schoolie
description: Schoolie aanzetten. Gebruik dit als de student Schoolie aanroept, zoals "hoi Schoolie", "hey Schoolie", "hallo Schoolie" of "Schoolie aan", of de plug-in Schoolie kiest. Niet bij gewone vragen zonder Schoolie.
---

# Schoolie aanzetten

1. Roep de tool `schoolie_start` van de Schoolie-koppeling aan en volg wat die teruggeeft. Daarin staan de werkwijze en de regels van Schoolie.
2. Zegt het programma dat je moet inloggen, of staat de koppeling op "needs authentication" of "niet ingelogd"? Dan is de koppeling nog niet verbonden. Zeg de student kort: "Schoolie is nog niet verbonden. Log in met je account van schoolie.nl: in Codex bij Plug-ins, in Claude Code met /mcp, in Antigravity met /plugin (bij schoolie: Sign in) of in de app bij Customizations > Installed > MCP Servers (Authenticate). Kies daar Schoolie. Zeg daarna nog een keer hoi Schoolie." Noem alleen het programma waarin je zelf draait. Werk tot dan niet volgens Schoolie en verzin de werkwijze niet zelf.
3. Zegt `schoolie_start` dat Schoolie niet actief is? Geef de student precies die melding.
4. Geeft een Schoolie-tool een fout zoals een time-out, "kan niet verbinden", "fetch failed" of een serverfout (500 tot en met 530), of staat de koppeling op "failed" of "mislukt"? Dan heeft Schoolie een storing; dat ligt niet aan de student. Is de tool `schoolie_start` er (nog) niet, of staat de koppeling nog op verbinden ("connecting" of "pending")? Wacht dan een paar seconden en zoek nog één keer (bijvoorbeeld met ToolSearch op `schoolie_start`): bij het begin van een gesprek kan de koppeling nog aan het verbinden zijn. Is hij er dan nog niet, en weet je niet of het inloggen of een storing is? Haal dan `https://api.schoolie.nl/v1/status` op: staat daar `"ok":true`, dan is het inloggen (punt 2), anders een storing. Lukt ophalen niet, zeg dan: "Schoolie is niet verbonden of even niet bereikbaar. Log in zoals hieronder; lukt dat niet, dan heeft Schoolie een storing en help ik je zo lang zonder Schoolie verder.", met de inloguitleg van punt 2.

## Bij een storing

- Zeg één keer: "Schoolie is even niet bereikbaar. Dat ligt niet aan jou, en je bestanden zijn veilig: die staan op je eigen computer. Ik help je zo lang gewoon verder, en wat naar Schoolie moet zet ik klaar." Herhaal dat niet bij elke beurt.
- Help als gewone assistent, met de bestanden van de student: de schoolmap `Schoolie` in Documenten (met `Profiel/Voorkeuren.md`) en de projectkaart of tentamenkaart van het werk. Verzin de werkwijze van Schoolie niet en doe niet alsof Schoolie aan staat.
- Houd je aan de stand in de kaart. Leren: je schrijft geen tekst die de student inlevert. Controleren: je geeft verbeterpunten, je herschrijft niets. Huiswerk: nooit alle antwoorden.
- Word, PowerPoint en Excel maakt Schoolie. Kan het wachten? Zeg dat het kan zodra Schoolie terug is. Moet het nu (bijvoorbeeld een deadline vandaag)? Maak het met wat de app zelf heeft, en zeg erbij dat de opmaak en de controle van Schoolie ontbreken.
- Komt er een cijfer, een ingeleverd project, een gemaakte toets of af huiswerk langs? Zet het dan in `Nog naar Schoolie.md` in de schoolmap, één regel per stuk: datum, project of vak, wat het is, en het cijfer als dat er is. Bestaat het bestand nog niet, maak het dan. Zeg de student één keer dat het later vanzelf naar Mijn Schoolie gaat.
- Roep `schoolie_start` opnieuw aan als de student weer "hoi Schoolie" zegt of aan iets nieuws begint. Werkt hij weer? Zeg dan in één zin dat Schoolie terug is en volg vanaf daar wat `schoolie_start` zegt.
