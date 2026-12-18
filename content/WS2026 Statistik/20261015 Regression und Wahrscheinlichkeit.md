---
tags:
  - WS2026
  - Statistik
---
# 6. Lineare Regression
Fragestellung: Wie steil ist die Gerade? Interpretation des Zusammenhangs zwischen x und y. 
$$
y = k*x+d
$$
Das ist die Formel für eine lineare Gleichung. 
Regression benötigt unbedingt eine Kausalität. x ist die Ursache, y ist die Wirkung. 
Das darf nicht Umgekehrt sein, oder fehlen. 

1. Schritt ist herauszufinden, welche Variable x und welche y ist. 
Bei jedem "normalen" Problem, verwenden wir diese Methode. Wenn eine andere verwendet werden sollte, braucht man hier einen guten Grund. 
## 6.1 Die einfache lineare Regression
$$
S(a) = \sum_{i=1}^n(y_i-a)^2 \\
S'(a) = -2 \sum_{i=1}^n(y_{i}-a)=0 \text{ Damit das ganze null wird, \\ muss das in der Klammer bereits null werden}
$$
Die Summe aller Zahlen - das arithmetische Mittel ist 0. Daher muss unser a das arithmetische Mittel sein.
$$
\hat{y} \text{ Immer wenn ich etwas schätze}
$$
-- Immer das Dach bei der Prüfung nehmen!!

**Regressionsgerade (Regressionsgleichung)**
$$
a = \bar{y}-b*\bar{x}
$$
$$
b = \frac{\left( \sum_{i=1}^nx_{i}*y_{i}-n*\bar{x}*\bar{y} \right)}{\sum_{i=1}^nx_{i}^2-n*\bar{x}^2}
$$
 
## 6.2. Das Bestimmungsmaß
Residuen:
$$
\hat{u}_{i}=y_{i}-\hat{y}_{i}
$$
Eigenschaften:
1. Summe aller Residuen ist 0
2. Das arithmetische Mittel der $\hat{\bar{y}}=\bar{y}$
3. Es gilt folgende Streuungszerlegung $$\sum_{i=1}^n(y_{i}-\bar{y})^2 = \sum_{i=1}^n(\hat{y}_{i}-\hat{\bar{y}})^2 + \sum_{i=1}^n(y_{i}-\hat{y_{i}})^2$$
**Bestimmtheitsmaß**
$$
R^2=\frac{\left( \sum_{i=1}^n(\bar{y_{i}}-\hat{\bar{y}})^2 \right)}{\sum_{i=1}^n(y_{i}-\bar{y})^2}=\frac{\text{Erklärte Streuung}}{\text{Gesamtstreuung}}
$$

## 6.3 Die multiple lineare Regression
Bei der Prüfung kann es sein, dass wir die Lineare Regression als Antwort erhalten und wir das Interpretieren müssen.

[[https://studyflix.de/statistik/multiple-regression-2149|Studyflix regelt]]

Bei einer linearen Regression bestimmt der Regressor um was sich diese Variable erhöht, wenn wir eine x nach rechts gehen. 


# 7. Wahrscheinlichkeitsrechnung
Normalerweise versucht man den Zufall auszuschließen und die Experimente wiederholbar zu machen. In der Statistik wollen wir bis zu einem gewissen Grad einen Zufallsgrad haben. 
## 7.1 Ergebnisraum und Ereignisse
Der Ergebnisraum wird mit S abgekürzt. Da sind alle möglichen Ergebnisse eines Zufallsexperiments enthalten. 

**Ereignisse**
a) Sicheres Ereignis S (= Ergebnisraum)
b) das unmögliche Ereignis (= leere Menge)

Ereignisse sind Teilmengen aus den Ergebnissen.
