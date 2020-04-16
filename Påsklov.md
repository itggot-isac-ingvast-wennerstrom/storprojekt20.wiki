Dag 1: 

Idag har jag fixat deafult values för min SQL databas samt gjort i ordning min view post slim för att visa ett inlägg av en användare i detta inlägget har jag lagt till så att man kan se vilka genrer inlägget tillhör, titel, bild, brödtext, och mängden points (likes) som ett inlägg har. 

Dag 2: 

Idag har jag för det mesta skapat CSS för hemsidan för att det ska bli lite finare. Efter jag gjorde detta har jag fixat så att man kan skapa comments och skrivit den Ruby/SQL/JavaScript koden som behövdes för att göra detta på ett snyggt sätt. 

Dag 3:

Idag har jag skapat ett form för kommentarer som gör att man kan ta bort dem från hemsidan och databasen. Efter detta påbörjade jag en process för att skapa en Update funktion för kommentarer men stötte på några problem med hur jag skulle lösa detta. Jag insåg också att man inte kan lägga till ON CASCADE DELETE för FOREIGN KEYS i databasen efter att man har lagt till något i den tabellen. Detta gjorde att för att kunna implementera denna funktionen i databasen så var jag tvungen att ta bort alla tabellerna och sedan lägga till dem på nytt. CASCADE DELETE funktionen ligger på FOREIGN KEYS för posts och användare i comments tabellen och för användare i posts tabellen. Detta gör att om en användare tar bort sin profil försvinner deras kommentarer och inlägg och om en användare tar bort ett inlägg försvinner kommentarerna på detta inlägget från databasen. 

Dag 4: 

Idag har jag gjort färdigt Update funktionen för comments och skrivit den sista JavaScripten som behövdes för att få färdigt funktionen på klientsidan på ett snyggt sätt.