Dokumentering:

2021-02-05:
Idag har mappstrukturen av hela projektet implementerats. Jag har också skapat ett antal basvyer i slim. Men jag har valt att primärt kopiera CSS koden från en tidigare uppgift vi hade då CSS inte bedöms. Jag har dessutom börjat på registreringsfunktionen och om allt fungerar som det ska bör nu databasen kunna ta upp nya användare. Detta gjorde jag likt TODO applikationen med en register sida med ett formulär på. Lösenordet är dessutom krypterat.


2021-02-12:
Idag har primärt varit en dag då jag försökt implementera funktionaliteten av ett MVC system. Särskilt model.rb satte jag igång med att skapa. Routesen ligger fortfarande kvar i Controllern, app.rb, men log in och register funktionaliteten sitter numera i model.rb. Register och log in tar som input det controller tagit upp som användarnamn och lösenord från formuläret och jämför det med databasen. Jag har även skapat en "Helper-Funktion" i model.rb som kopplar till databasen. Mer än det har jag bråkat med att försöka få register funktionen att fungera då den inte verkar hitta min route överhuvudtaget. Jag har frågat Emil om hjälp men hittils har vi inte nått en slutsats till vad problemet kan härstamma från.

2021-02-26
Under dagens lektion har registrering och login funktionaliteten fixats. Problemet var simpelt nog att min databasfil låg i fel mapp och därför inte kunde hittas. Därefter skapades en index fil vy där schemat ska visas. Efter det insåg jag att det var svårt att bestämma vilka användare som tillhörde vilken skolklass. Jag började därför jobba med att lägga till en dropdown meny i registrerings formuläret där man kan välja klass. Dropdown menyn ska få sitt innehåll automatiskt, alltså alla klasser som finns i databasen, genom en helper funktion och en each loop som loopar igenom alla klasser som helper funktionen tar fram. På så sätt kommer administratören kunna lägga till och ta bort klasser utan att registreringsformuläret utdateras.

2021-03-05:
Under dagens lektion har inte mycket ådskakommits eftersom mycket av lektionen gick åt till en genomgång och jag var tvungen att lämna tidigare för ett prov men jag har stött på ett antal problem idag. Primärt med att dropdown menyn som ska finnas i min registerings vy, baserad på en each loop av alla klasser från databasen inte fungerar. Jag kommer att vidare undersöka problemet nästa lektion.