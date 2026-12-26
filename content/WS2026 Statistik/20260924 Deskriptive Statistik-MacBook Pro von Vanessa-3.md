---
flashcards:
  q-p3ht: { nid: 1798272370787, hash: q6ixh2m8, sync: nxp73in2 }
  q-upp6: { nid: 1798272369729, hash: frwj5wi8, sync: 92ark7wv }
  q-qad9: { nid: 1798272369770, hash: mtkqsivt, sync: ha2xejm4 }
  q-stkw: { nid: 1798272369820, hash: wjskjrgc, sync: jc6e5hb7 }
  q-mpff: { nid: 1798272369882, hash: 4wuyxzf2, sync: 5b9gp7ir }
  q-tp6b: { nid: 1798272369914, hash: zjxxy9ts, sync: u7ej2k5y }
  q-ddpv: { nid: 1798272369972, hash: s2ig5vms, sync: xb3kt5k9 }
  q-s3pk: { nid: 1798272370018, hash: sjdrn24x, sync: h2ijrj6t }
  q-322n: { nid: 1798272370108, hash: 8pn8z4te, sync: n69e6kdx }
  q-susn: { nid: 1798272370293, hash: p9fmeg53, sync: 8f3pp7qu }
  q-6q99: { nid: 1798272370454, hash: zun28qyw, sync: qvwn926v }
  q-kri6: { nid: 1798272370624, hash: uxc2h26s, sync: 64t6ay32 }
tags:
  - WS2026
  - Statistik
---

# Kapitel 1: Grundlagen


**Grundgesamtheit** ist die Grundlage aller beobachtbarer Realitäten. Bei einer Wahlumfrage kann man nie die gesamte Bevölkerung befragen, sondern nur einen Teil. 

#Stichprobe
Entweder wir wählen eine zufällige Stichprobe oder wir gehen gezielt auf die Kriterien zu, die wichtig sind, um eine repräsentative Stichprobe zu gewinnen. 
Man versucht das so zu gewichten, dass es möglichst der Realität entspricht oder aber, man holt tatsächlich so viele Daten ein wie benötigt. 


Ein Merkmal, ist die Eigenschaft an sich. 
Die Merkmalsausprägung ist der Wert den dieses Merkmal annimmt. 

#Quantitativ #Qualitativ
Quantitativ ist die Menge und solche Eigenschaft ist es, dass sie sich von Natur aus durch Zahlen ausdrücken können. Zahlenmerkmale, mit denen man sinnvoll weiterrechnen kann. 
Telefonnummern sind Qualitativ, weil man damit nicht rechnen könnte. 

Was ist der Unterscheid von Qualitativen und Quantitativen Eigenschaften :: Quantitative sind Merkmale, welche von Natur aus durch Zahlen ausgedrückt werden können, und mit denen man rechnen kann. Qualitative Merkmale sind nicht zum rechnen da.
^q-p3ht

#Diskrete_Merkmale #Stetige_Merkmale
Diskrete Merkmale können einzelne vorbestimmte Werte annehmen. (Anzahl Personen in einem Raum, Tierart) .
Stetige Merkmale sind Merkmale, die innerhalb eines Intervalls, jeden beliebigen Wert annehmen können. 
Geldmengen sind praktisch stetig, weil sie sehr fein sind, prinzipiell aber diskret. 

Was ist der Unterscheid von Diskreten und Stetigen Merkmalen? :: Stetige sind jene Merkmale welche  innerhalb eines Intervalls jeden beliebiegen Wert annehmen können. Diskrete Merkmale können vorbestimmte Werte annehmen (z.B. Anzahl Personen im VO Saal)
^q-upp6

Was versteht man unter einer Verteilung des Merkmals? :: Unter einer Verteilung versteht man die Zuordnung der Merkmale zuden Objekten der Gesamtheit
^q-qad9

Bestandsdaten, sind Daten die man sinnvollerweise zu einem beliebigen Zeitpunkt messen kann. 
Stromdaten sind Daten die man nicht zu einem beliebigen Zeitpunkt messen kann. - Daten die "unendlich" kurze Ereignisse, die man mit einem Intervall drüber gehen muss. 

Skalenniveau ist etwas wo man etwas Klassifiziert. 
Nominalskala ist keine Zahl die man misst, aber man kann sagen, dass eine ist größer als das andere (Was nutzt ihnen mehr?)
Metrische Skala wenn man etwas genau zuordnen kann. (Messbar)

Verteilung ist die Zuordnung der einzelnen Werte auf die Individuen. 
Ein Mittelwert - es reicht aus, wenn man alle Körpergrößen kennt, und muss das nicht zu einer Person zugeordnet werden. 
Wenn wir wissen müssen, wie sich das Verhält zum Gewicht, muss man wissen welche Paare es gibt. 

Häufigkeiten

Absolute - wie oft ein Datenpunkt in einem Datensatz vorkommt. 
Werden mit einem h dargestellt. 

$$
h_{i}

$$



Bsp: wenn ein Aktienkurs wie der Dow logarithmiert wird, dann wird das besser sichtbar, wie die Änderungen sind. Der Logarithmus sorg dafürt, dass multiplikative Dinge Additiv werden und exponentielle multiplikativ. 

Beispiel: 1.4 
Jeder Wert innerhalb der Zeitreihe durch den ersten Wert * 100
Wenn wir das mit jedem Datensatz macht, dann kann man die Werte gut vergleichen.  (Indexierung)

# Kapitel 2: Mittelwerte
## 2.1. Arithmetisches Mittel (Durchschnitt)
$$
\bar{x} = \frac{(x_{1}+...+x_{n})}n = \frac{1}n \sum_{i=1}^{n}{x_{i}}
$$


Man kann zeigen, dass die Summe aller Differenzen zum Mittelwert = 0 ist. 

Wann nimmt man das Arithmetische Mittel :: Wenn man den Mittelwert aller Werte haben möchte. Weniger Aussagekräftigt bei einzelnen Ausreißern. 
^q-stkw

**Gewichtetes arithmetisches Mittel**
$$
\bar{x} = \frac{a_1*h_1+...+a_k*h_k}{n} = \frac{1}{n}\sum_{i=1}^{k}a_i*h_i
$$

Beispiel mit tankpreisen. 
Durchschnittlicher Preis pro Liter. 
P_1 = 1,90; Q_1 = 4000L; 
P_2 = 2,10; Q_2 = 1000L
$$
\bar{x}=\frac{1,90*4000+2,10*1000}{5000} = 1,94
$$

### Eigenschaften
Es kann Prinzipiell nur für **Quantitative Werte** Verwendet werden.
Bei der Berechnung, kommt ein Wert heraus, der nicht unbedingt in den bestehenden Daten vorkommt. 

## 2.2 Geometrisches Mittel
Typischerweise für Zeitreihen verwendet. 
Wenn vermutet wird, dass es zu einem exponentiellen Wachstum kommt. 

$$
r_i = \frac{x_{i+1}-x_i}{x_i} = \frac{x_i+1}{x_i}-1
$$

Bei Frage: wie hoch ist die durchschnittliche Wachstumsrate über einen Zeitraum. 

$$
x_{i+1} = x_i(1+r_i)
$$

Durchschnittliche Wachstumsrate:
$$
r = \sqrt[3]{(1+r_1)*(1+r_2)*(1+r_3)}-1
$$


Geometrisches Mittel also: 
$$
G = \sqrt[n]{z_1*z_2*...*z_n}
$$

Geometrisches Mittel unbedingt verwenden bei exponentiellen Wachstum. 

Wann nutzt man das geometrische Mittel :: Wenn wir die durchschnittliche Wachstumsrate über einen Zeitraum wissen wollen
^q-mpff
## 2.3. Modus, Median und Quantile
Modus - der Wert der am häufigsten vorkommt.

Eigenschaften:
- Kann auch für Qualitative Werte herangezogen werden. 
- Der Modus selbst muss auch in den Daten vorkommen
* Weniger empfindlich gegenüber Ausreißern

Median - wir sortieren die Zahlen der Größe nach und nehmen die Mitte heraus. 
für ungerade:
$$
\text{Median} = \left\{\begin{array}{11} x_{(\frac{n+1}2)} \textrm{ für n ungerade}
\\ \frac{1}2 * (x_{\frac{n}2}+x_{\frac{n}n+1}) \textrm{ für n gerade} \end{array} \right\} 
$$

Wann nutzen wir den Median :: Wenn wir Ausreißer in unseren Daten haben, um eine Aussagekräftigere Mitte zu finden.
^q-tp6b
# Kapitel 3: Streuung und Konzentration
## 3.1. Varianz und Standardabweichung

Grundlage für Berechnung der Varianz. 

$$
(x_i-\bar x)^2
$$

Diese quadrierte Differenz ist ein zentraler Bestandteil der Statistik. 

Definition Streuung :: Wie weit die einzelnen Daten vom Mittelwert entfernt liegen.
^q-ddpv

Standardabweichung
$$
s^2 = \frac{1}n\sum_{i=1}^{n}(x_i-\bar x)^2
$$

$s = \sqrt{s^2}$ nennt man die Standardabweichung.

Problem: Ich gebe ein Längenmaß in die Formel und bekomme ein Flächenmaß heraus. Daher zieht man wieder die Wurzel. 

Die Standardabweichung ist eine Annäherung an die mittlere Abweichung vom Mittelwert. 

## 3.2. Variationskoeffizient
$$
VC = \frac{s}{\bar x}
$$

... 3.3. und 3.4 hat Chatty super erklärt. No Notes

Wieso berechnen wir den Variationskoeffizienten? :: Um zwei verschiedene Streuungen vergleichen zu können. Damit kommen wir auf eine korrigierte / bereinigte Streuung.
^q-s3pk

Was sagen die z-Werte aus? :: Damit kann jeder x Wert normiert werden und einem Z Wert zuordnen.
^q-322n

Was ist die Aussage des Lorenz-Münzner-Koeffizienten :: Bestimmt wie stark die Anteile auf einen Teil konzentriert sind. 
^q-susn

Zwischen welchen Daten kann sich Lorenz Münzner bewegen? :: -1 <= x <= 1
^q-6q99

Für was wird der Herfindahl Index verwendet? :: Zur Messung der absoluten Konzentration.
^q-kri6

