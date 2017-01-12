##  Beschreibung
Bei der Subroutine _Solver_ handelt es sich um eine [Subroutine](https://github.com/friedirchulrich/solver/wiki/Wikistandarts), die der Übersichtlichkeit diesen soll. Zunächst werden hier Vorberechnung vorgenommen (Spannungstensor und Viskosität) und dann die einzelnen Gleichungen der Navierstokesgleichung aufgerufen. Zum Schluss werden die neu errechneten Zustandsgrößen (t+1) in die Variablen des alten Zeitschrittes übergeben. 
## Aufbau
* Subroutine _Sutherland_
* Subroutine _Spannungstensor_
* Subroutine _Conti_
* Subroutine _xmom_
* Subroutine _ymom_
* Subroutine _zmom_
* Subroutine _energy_
* Variablen überschreiben