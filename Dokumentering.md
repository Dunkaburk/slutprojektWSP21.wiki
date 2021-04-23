ER-Diagram:


Dokumentering:

2021-02-05:
Idag har mappstrukturen av hela projektet implementerats. Jag har också skapat ett antal basvyer i slim. Men jag har valt att primärt kopiera CSS koden från en tidigare uppgift vi hade då CSS inte bedöms. Jag har dessutom börjat på registreringsfunktionen och om allt fungerar som det ska bör nu databasen kunna ta upp nya användare. Detta gjorde jag likt TODO applikationen med en register sida med ett formulär på. Lösenordet är dessutom krypterat.


2021-02-12:
Idag har primärt varit en dag då jag försökt implementera funktionaliteten av ett MVC system. Särskilt model.rb satte jag igång med att skapa. Routesen ligger fortfarande kvar i Controllern, app.rb, men log in och register funktionaliteten sitter numera i model.rb. Register och log in tar som input det controller tagit upp som användarnamn och lösenord från formuläret och jämför det med databasen. Jag har även skapat en "Helper-Funktion" i model.rb som kopplar till databasen. Mer än det har jag bråkat med att försöka få register funktionen att fungera då den inte verkar hitta min route överhuvudtaget. Jag har frågat Emil om hjälp men hittils har vi inte nått en slutsats till vad problemet kan härstamma från.

2021-02-26
Under dagens lektion har registrering och login funktionaliteten fixats. Problemet var simpelt nog att min databasfil låg i fel mapp och därför inte kunde hittas. Därefter skapades en index fil vy där schemat ska visas. Efter det insåg jag att det var svårt att bestämma vilka användare som tillhörde vilken skolklass. Jag började därför jobba med att lägga till en dropdown meny i registrerings formuläret där man kan välja klass. Dropdown menyn ska få sitt innehåll automatiskt, alltså alla klasser som finns i databasen, genom en helper funktion och en each loop som loopar igenom alla klasser som helper funktionen tar fram. På så sätt kommer administratören kunna lägga till och ta bort klasser utan att registreringsformuläret utdateras.

2021-03-05:
Under dagens lektion har inte mycket ådskakommits eftersom mycket av lektionen gick åt till en genomgång och jag var tvungen att lämna tidigare för ett prov men jag har stött på ett antal problem idag. Primärt med att dropdown menyn som ska finnas i min registerings vy, baserad på en each loop av alla klasser från databasen inte fungerar. Jag kommer att vidare undersöka problemet nästa lektion.

2021-03-12:
Jag har nått en total flaskhals i dropdown menyn där man ska välja klass. På något sätt verkar ingenting riktigt fungera. Jag valde därför att tills vidare gå vidare till att tänka på hur jag ska lösa det framtida problemet av hur jag ska kalla på lektionerna till klassernas scheman. Jag har för tillfället manuellt skapat 11 st lektioner i databasen. För att uppnå en många till många relation ska jag se till att från index.slim, beroende på vilken klass eleven tillhör, kalla på ett flertal element från lektions-tabellen som tillsammans skapar ett komplett schema. Men jag är osäker på hur man skulle kunna välja att kalla på flera element samtidigt endast utifrån ett enda schema.

2021-03-19:
Jag har idag fortfarande inte lyckats lösa problemet. Jag testade att föra över klasserna via locals men utan vidare resultat. Jag testade också att använda en helper funktion för att skapa en each loop i slim filen men det fungerade ej. Min variabel verkar odefinerad på specifikt min dator för att när Emil testar koden fungerar allt väl. Jag ska försöka lösa det till nästa gång.

2021-03-26:
Idag har jag äntligen löst problemet jag hade tidigare. Efter att ha startat om och ändrat aningen i en route fungerar det plötsligt som det ska. Det jag istället jobbar på nu är att se till att varje klass kan få ett eget schema som byggs från ett antal lektioner som finns inne i databasen som en tabell. Samma lektion ska allså kunna finnas på flera olika scheman samtidigt i en förrutbestämd ordning. Alltså en många-många relation. Jag hoppas kunna gå djupare in i det nästa lektion

2021-04-23:
Sedan min senaste dokumentering har mycket nytt skett. Först och främst fungerar registeringen och inloggningen som önskat nu där användaren får välja en klass, ett användarnamn och lösenord som i sin tur sparas i min databas. Sedan har jag lyckats lösa en många till många relation mellan klasserna och lektionerna. Hur det fungerar är att varje klass har ett antal lektioner var. Men att lektionerna kan tillhöra flera olika klasser. Jag ådstakom detta genom en relationstabell mellan klasserna och lektionerna och med hjälp av SQL kan jag nu hämta ut alla lektioner ur ett schema baserat på användar ID:t som eleven har. Sist men inte minst har jag sett till att göra rent min app.rb kod genom att göra alla komplexa funktioner till helper funktioner vilket borde göra logiken bakom app.rb enklare att förstå.