# Website

Voor deze opdracht heb ik gekozen voor de website van de Bijenkorf, ik heb deze website gekozen omdat ik er zelf vaak op zit en het vaak gebruik. De link naar de website: https://www.debijenkorf.nl/

## Lighthouse score 

![Schermafbeelding 2022-10-31 om 14 05 36](https://user-images.githubusercontent.com/112861488/199015515-11940f53-febd-44d2-a0a7-4435fd565ea7.jpeg)

De website heeft een score van 86, dit is een redelijk hoge score maar er zijn wel wat verbeter punten en het kan nog beter. Ik zie een paar errors staan die naar mijn mening niet al te lastig zijn om op te lossen. 

## Foute uitkomsten en oplossingen 

* Image elements do not have [alt] attributes --> Oplossing: Een 'alt' attribuut bij foto's zetten met een korte beschrijving, dit maakt het ook gelijk een stuk beter voor mensen die bijvoorbeeld gebruik maken van een screenreader.

* [user-scalable="no"] is used in the <meta name="viewport"> element or the [maximum-scale] attribute is less than 5. --> Oplossing: De 'user-scalable = no' weg halen, zodat mensen kunnen inzoomen, dit maakt het ook gemakkelijk voor mensen die bijvoorbeeld een oog afwijking hebben.

## Goede uitkomsten en uitleg

* [aria] attributes match their roles & aria attributes are valid and not misspelled --> Dit betekent dat alles wat met aria te maken heeft goed benoemd/gespeld is en matchen. Dit zorgt ervoor dat een screenreader bijvoorbeeld ook minder belangrijke stukken over zou kunnen slaan.

* Buttons have an accessible name --> Als bottoms geen accessible name zouden hebben, zouden screenreaders de button als 'button' voorlezen. Dus is het belangrijk dat buttons een goeie naam krijgen zodat dat voorlezen wordt. 

* The page contains a heading, skip link, or landmark region --> Dit zorgt ervoor dat mensen die alleen een toetsenbord kunnen gebruiken, makkelijk door de website kunnen gaan. 

* Background and foreground colors have a sufficient contrast ratio --> Dit betekent dat de achtergrond en de voorgrond een duidelijke kleur hebben waardoor alles leesbaar is.

* Lists contain only li elements and script supporting elements script and template --> Dit zorgt ervoor dat de screen reader Lists goed kan uit lezen.

* List items li are contained within ul or ol parent elements --> Screen readers hebben dit nodig om ze uit elkaar te kunnen houden en vervolgens goed uit te spreken.



