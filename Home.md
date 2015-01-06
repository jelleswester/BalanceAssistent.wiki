## Android Application Proposal - Balance Assistent

_Name: Jelles Wester;_
_Std Number: 10004531;_
_Course: Programming Project;_
_Date: 6-1-2015_

### Kort samengevat:
Een applicatie die de gebruiker helpt met zijn financiën. De applicatie weergeeft het saldo van de gebruiker en biedt de optie om inkomsten erbij op te tellen en uitgaven ervan af te trekken. De gebruiker kan zijn transactie geschiedenis bekijken. In de uitgebreide versie kunnen prognoses gemaakt worden, spaarplannen opgesteld worden, vaste inkomsten en uitgaven toegevoegd worden en alle gegevens per email verstuurd worden. Ook kan er binnen de applicatie gebruik gemaakt worden van een simpele rekenmachine.

### Wat is het probleem?
Veel kinderen/studenten/jongeren én volwassenen hebben vaak geen flauw idee hoeveel geld ze op een gegeven moment hebben. Ze geven daarom ook vaak veel te veel uit en moeten dan weer gaan lenen om vaste lasten te kunnen betalen.  De BalanceAssistent applicatie biedt hulp en leert deze mensen om bewuster met hun geld om te gaan.

### Wat doet deze app? (Minimum viable project)
De BalanceAssistent applicatie heeft een aantal kerntaken:

1.	Het houdt het huidige saldo van de gebruiker bij, waarbij de optie wordt geboden om dit ook onder te verdelen in meerdere bankrekeningen en/of contant geld. 
2.	De applicatie biedt middels een knop de mogelijkheid om inkomsten toe te voegen aan de verschillende onderdelen van het saldo (rekening/cash) van de gebruiker.
3.	De applicatie biedt middels een knop de mogelijkheid om uitgaven toe te voegen aan de verschillende onderdelen van het saldo (rekening/cash) van de gebruiker.
4.	De applicatie biedt de mogelijkheid om terug tekijken welke uitgaven en inkomsten de gebruiker had sinds hij gestart is deze applicatie te gebruiken.

### Hoe ziet de app eruit?
De applicatie zal bestaan uit verschillende activities. Een simpele mockup van elke activity zal hier achtereenvolgens worden besproken en ook hoe er genavigeerd kan worden door de gebruiker tussen de verschillende activities.

##### Activity 1: Current Balance

![] (https://github.com/jelleswester/BalanceAssistent/raw/master/Doc%20pictures/Activity1_current_balance.png)
![](https://github.com/jelleswester/BalanceAssistent/raw/master/Doc%20pictures/Activity1_menu.png)

Als de gebruiker de applicatie opstart zal de main activity genaamd CurrentBalance openen. De gebruiker krijgt hierin zijn huidige saldo te zien. Verder is er onderaan een knop wat zal leiden tot een overzicht van het saldo. Dit overzicht zal later worden besproken, omdat het in een andere activity wordt geplaatst. 

Daarnaast kan de gebruiker op de menuknop drukken. Er zal een klein menu verschijnen met alle opties die de applicatie biedt. Als de gebruiker een van deze opties aanklikt zal er een nieuwe activity openen.

##### Activity 2: Set Balance

![](https://github.com/jelleswester/BalanceAssistent/raw/master/Doc%20pictures/Activity2_set_balance_1.png)
![](https://github.com/jelleswester/BalanceAssistent/raw/master/Doc%20pictures/Activity2_set_balance_2.png)
![](https://github.com/jelleswester/BalanceAssistent/raw/master/Doc%20pictures/Activity2_set_balance_3.png)

Wanneer de gebruiker in het menu van activity 1 ‘set balance’ aanklikt, zal activity 2 genaamd SetBalance openen. In deze activity kan de gebruiker zijn huidige saldo voor de eerste keer instellen.  Eerst wordt de gebruiker gevraagd naar het aantal bankaccounts dat de gebruiker in zijn overzicht wil weergeven. Vervolgens wordt er voor ieder account gevraagd naar een naam voor dat account en het huidige bedrag op die rekening. Tot slot wordt er  gevraagd naar het huidige bedrag aan contanten dat in bezit is van de gebruiker. Wanneer dit is bevestigd, zal de gebruiker terug gaan naar activity 1, waar het zijn huidige saldo kan bekijken.

##### Activity 3: Add Income

![](https://github.com/jelleswester/BalanceAssistent/raw/master/Doc%20pictures/Activity3_add_income.png)

Wanneer de gebruiker in het menu van activity 1 ‘add income’ aanklikt, zal activity 3 genaamd AddIncome openen. In deze activity kan de gebruiker een bedrag toevoegen aan zijn huidige saldo. De gebruiker wordt gevraagd naar wat, hoeveel en waaraan het bedrag toegevoegd moet worden. De gebruiker kan uit een dropdown menu kiezen waaraan het toegeschreven moet worden.

##### Activity 4: Subtract Expense

![](https://github.com/jelleswester/BalanceAssistent/raw/master/Doc%20pictures/Activity4_subtract_expense.png)
 
Wanneer de gebruiker in het menu van activity 1 ‘subtract expense’ aanklikt, zal activity 4 genaamd SubtractExpense openen. In deze activity kan de gebruiker een bedrag van zijn huidige saldo aftrekken. De gebruiker wordt gevraagd naar wat, hoeveel en waarvan het bedrag afgetrokken moet worden. De gebruiker kan uit een dropdown menu kiezen waarvan het afgetrokken moet worden.

##### Activity 5: Overview

![](https://github.com/jelleswester/BalanceAssistent/raw/master/Doc%20pictures/Activity5_view_history.png)
 
Wanneer de gebruiker in het menu van activity 1 ‘view history’ aanklikt, zal activity 5 genaamd Overview openen. In deze activity kan de gebruiker zien welke bedragen er opgeteld en afgetrokken zijn van zijn saldo sinds hij zijn saldo heeft ingesteld. Het geeft een duidelijk overzichtje.

##### Activity 6: View Details Balance

![](https://github.com/jelleswester/BalanceAssistent/raw/master/Doc%20pictures/Activity6_view_details.png)
 
Wanneer de gebruiker in activity 1 op de ‘view details’ knop klikt, zal activity 6 genaamd ViewDetailsBalance openen. In deze activity krijgt de gebruiker zijn huidige saldo te zien, verdeeld over zijn verschillend rekeningen en contanten.
Welke functionaliteiten moeten er geïmplementeerd worden?
Het belangrijkste dat voor deze applicatie geïmplementeerd moet worden is het opslaan van alle getallen. Hiervoor zal de SharedPreferences Class gebruikt worden. Met SharedPreferences is het mogelijk lokaal op de telefoon van de gebruiker kleine hoeveelheden data op te slaan.  Aangezien het hier gaat om het opslaan van getallen zal dit mogelijk moeten zijn.

 
### Welke extra opties (nice to have features) kunnen er verder geimplementeerd worden?
Extra opties kunnen simpelweg toegevoegd worden aan het menu in activity 1. Hieronder staan een aantal extra features opgesomd welke geïmplementeerd zouden kunnen worden.

1. De gebruiker zou ook vaste inkomsten kunnen toevoegen, waarbij hij een melding krijgt op de dag dat deze inkomsten binnenkomen. Deze melding zou dan een soort van vraag bevatten of de inkomsten kloppen en ook daadwerkelijk zijn binnengekomen. Op deze manier wordt de gebruiker geholpen om zijn financiën bij te houden. Eenzelfde optie zou ook voor vaste uitgaven kunnen worden geïmplementeerd.

2. De gebruiker zou ook een prognose optie moeten kunnen krijgen om een inschatting te kunnen krijgen van zijn saldo over een bepaalde tijd.
 
3. De gebruiker zou ook gebruik kunnen maken van een spaarfunctie waarbij uitgerekend wordt hoeveel er maandelijks (extra) gespaard moet worden om over een bepaalde tijd een bepaald bedrag te hebben, bijvoorbeeld voor een vakantie. 

4. Er zou ook een rekenmachine toegevoegd kunnen worden waarmee de gebruiker snel binnen de applicatie berekeningen kan maken.

5. Er zou een optie kunnen komen om de financiën over te zetten in een excel bestand, wat vervolgens verstuurd kan worden per email.