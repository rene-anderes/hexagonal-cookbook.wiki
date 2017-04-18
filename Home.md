# Hexagonal Architecture
## Motivation
Die Architekturüberlegungen von [Alistair Cockburn](http://alistair.cockburn.us) Cockburn die er '[hexagonale architecture](http://alistair.cockburn.us/Hexagonal+architecture)' nennt, inspirierte mich zu dieser Umsetzung.

Die Idee: Ein Framework für die Verwaltung von Rezepten auf Basis der hexagonalen Architektur. Der Anwender diesers Frameworks muss nur die entsprechenden Ports implementieren (die Implementierungen heissen dann Adapter) und kann damit Rezepte erfassen, mutieren und löschen. 

Vorteile: 
* Einfache Testbarkeit, da keine direkte Abhängigkeit zwischen UI, Repository und Notification besteht.
* Einfaches Auswechseln von UI, Repository und Notification je nach Bedarf

## Architektur
### Komponentenübersicht
![Component Diagram](https://github.com/rene-anderes/hexagonal-cookbook/blob/master/docu/Component%20Diagram.jpg)

### Klassendiagramm
![Class Diagramm](https://github.com/rene-anderes/hexagonal-cookbook/blob/master/docu/Domain%20Class%20Diagram.jpg)

## Informationen
* Alistair Cockburn: [hexagonale architecture](http://alistair.cockburn.us/Hexagonal+architecture)
* DZone: [Hexagonal Architecture Is Powerful](https://dzone.com/articles/hexagonal-architecture-is-powerful)
* DZone: [Hello, Hexagonal Architecture](https://dzone.com/articles/hello-hexagonal-architecture-1)
