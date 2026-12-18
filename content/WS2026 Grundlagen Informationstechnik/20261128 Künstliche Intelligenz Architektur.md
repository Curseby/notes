---
tags:
  - WS2026
  - GLIT
---
Foliensatz: Modul 6
![[Pasted image 20261128132549.png]]

Beispiel: Wir geben eine Zahl hinein, diese werden summiert. Das Ergebnis ,die Summe, wird in einer Funktion eingesetzt. Das Ergebnis auf der y Achse ist das Ergebnis des Outputs. 
Eine Simlulation zum Verständnis kann man lt. Folien hier machen: [[Modul6_KI-KNN.pdf#page=15&annotation=92R|Modul6_KI-KNN, Seite 15]]


Wo steckt das Gewicht einer AI - in den Gewichten der Neuronen. 

Der Stoff heute und nächstes Mal ist super wichtig, dass ist der Kern der Prüfung. 

## Emergenz
Wenn wir einen Kiselstein nehmen - hat der keine Intelligenz und kann nichts. Auch ein Haufen Kieselsteine hat keine Intelligenz. Also keine Emergenz. 
Wenn wir das Gehirn hernehmen und ein Neuron nehmen, hat dieses ebenso eine geringe Emergenz. Aber je mehr, desto mehr Emergenzen hat das.

Wir lernen durch Erfahrung von Sachen. 
Vor allem durch Wiederholung. Wir sind Recht sicher, dass der Mensch, viel mehr lernt, als es offensichtlich erkennen kann. 

## Wo ist das Wissen
Bei künstlichen neuronalen Netzen, besteht das Wissen aus Gewichten (Zahlen) welche im Training angepasst werden.

Der Learning Prozess, ist das verändern von Gewichten um aus den Fehlern zu lernen.

## Komponenten des künstlichen Neurons

Input sind Zahlen. Diese werden mit w (Gewichten) multipliziert. Das wird summiert. Eingänge mit Gewichten summieren und umwandeln. 

Wir gehen im Modell immer Schicht für Schicht. Hinten hat man dann evtl auch mehrere Ergebnisse. 

- Gewichte und Bias
	- Parameter 
- Aktivierungsfunktion
	- Ausgabe eines Neurons
- Schichten
	- Eingabe, Ausgabe und Hidden Layer
- Verlustfunktion
	- Messen wie groß die Fehlerquote ist und lasse es zurück propagieren
- Optimierer
	- Anpassen von Gewichten und Bias
- Lernrate
	- Steuer die Größe der Aktualisierungsschritte (wie schnell verändere ich Gewichte)
- Epoche
	- Anzahl der Durchläufe

Wir verwenden in diesen Aktivierungsfunktionen oft die eulersche Zahl, weil sich diese leicht ableiten lässt.

Lernen tut eine AI über die Ableitung. Um wie viel vergrößere oder verkleinere ich ein Gewicht. 

## Backpropagation
Es gibt einen Vorwärtsdurchlauf und dann gehe ich zurück und ändere die Gewichte. Das ist ein Verfahren, dass zwar schon älter ist, aber immer noch verwendet wird. 

## Trainingsprozess
Wenn wir diese Systeme trainieren, werden die Parameter anhand der Daten die ich trainiert angepasst. 
Ziel ist, dass das System neue Sachen erkennen kann, nicht die bisherigen. 

Der erste Schritt im Prozess ist, dass ich die Daten oft normalisieren muss. Größe in Meter, aber das Gewicht in kg. Wir müssen das normalisieren damit sie vergleichbar werden.

Beim Overfitting muss man einen guten Zeitpunkt finden zu stoppen, damit wir das Set nicht zu stark auf das Trainingsset abbilden können.


