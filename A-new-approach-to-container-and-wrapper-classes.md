> by Kevin Powell<br>
> https://www.youtube.com/watch?v=c13gpBrnGEw&t=413s

In deze video praat hij over hoe je een grid lijnen namen kan geven. Deze namen kan je vervolgens gebruiken om elementen tussen te plaatsen. Dit doe je door op de children te zeten `grid-template-column: page`, nu zet het de child van page-start tot page-end. Het is best wel complex, ik heb het toegepast op mijn blog website https://www.iloveweb.nl/, ik heb het meerdere keren bewerkt, verander, opgegeven en doorgegaan om dit werkende te krijgen. Het is cool hoe het werkt, de usercase om dit toe te passen is anders dan de reden hoe ik het nu op mijn website gemaakt heb. Dit is waarom het waarschijnlijk zo lastig is. 

In normale situatie tellen de lijnen op van 1, 2, 3, enz. maar als je deze aan past moet je sommige dingen ook anders doen. Stel ik wil de grid-column aanpassen noormaal zou ik dat als `grid-column: 1/3` of `grid-column: span 2` doen, maar nu bestaat deze nummer niet meer zou je het moeten veranderen naar `grid-column: column-naam/column-naam`.

Grid heeft zo veel methodes om het te stylen, bouwen en meer waardoor het lastig kan wezen om de juiste keuze te maken hoe je het wilt gebruiken. 