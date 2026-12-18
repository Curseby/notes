---
tags:
  - WS2026
  - Statistik
---
>Disjunkt sind Mengen die sich gegenseitig ausschließen
## 7.2 Die relative Häufigkeit eines Ereignisses
Ist der Anteil von Ereignissen die auf ein spezielles Ereignis zurückzuführen ist. 
(Was ist die Anzahl der Frauen hier im Raum)
Man kann Wahrscheinlichkeiten sehr ähnlich zur relativen Häufigkeit interpretieren. 
Wahrscheinlichkeiten liegen zwischen 0 und 100% -> Die Summe aller Wahrscheinlichkeiten liegen bei 100%. 
Relative Häufigkeiten beziehen sich auf Ereignisse, welche uns bereits bekannt sind, Wahrscheinlichkeiten sind uns noch unbekannt. 

Relative Häufigkeit
$$
R_{n}(A)=\frac{\text{Anzahl der Versuche bei denen A eingetreten ist}}{\text{Anzahl n der bisherigen Versuche}}
$$
Je Häufiger wir ein Experiment wiederholen, desto näher sollten wir an dieser Wahrscheinlichkeit ankommen. 


> [!Relative Häufigkeit] Relative Häufigkeit Definition
> 1. 0 $\leq R_n(A)\leq$ 1
> 2. $R_n$(S)=1
> 3. $R_n(\bar{A})$=1-$R_n(A)$
> 4. $R_n(A)\leq R_{n}(B)$
> 5. $R_{n}(A \cup B) = R_{n}(A)+R_{n}(B)$

## 7.3 Der Begriff der Wahrscheinlichkeit

Laplace-Definition

$$
P(A)=\frac{\text{Anzahl der Elemente in A}}{\text{Anzahl der Elemente in S}} \\ \\
\text{Ergebnisraum S ist endlich}\\
 \text{Alle Ergebnisse sind gleichmöglich }  
$$
oder auch:
$$
P(A)=\frac{\text{Anzahl der günstigen Fälle}}{\text{Anzahl der möglichen Fälle}}
$$

**Schwachstellen:**
* Wir arbeiten mit einem endlichen Ergebnisraum
* Alle Ereignisse müssen gleich Wahrscheinlich sein



> [!Wahrscheinlichkeitsaxiome] Wahrscheinlichkeitsaxiome
> A1. Wie Wahrscheinlichkeit von A liegt zwischen Null und Eins
> A2. Die Wahrscheinlichkeit des sicheren Ereignisses S ist gleich 1
> A3. Sind $A_{1},A_{2,\dots}$ Ereignisse, die sich gegenseitig ausschließen, dann ist die Wahrscheinlichkeit, dass mindestens einer dieser Ereignisse eintritt, gleich der Summe ihrer Wahrscheinlichkeiten

Folglich:
$$
P(\bar{A})=1-P(A)\\
P(\emptyset)=0\\
P(A \cup B)=P(A)+P(B)-P(A \cap B)
$$


## 7.4. Wahrscheinlichkeit und Kombinatorik
Fragestellungen in der Kombinatorik:
a) Soll bei der Auswahl der Objekte auch deren Anordnung berücksichtigt werden?
b) Soll die Auswahl der Objekte mit oder ohne Zurücklegen durchgeführt werden?


> [!Kombinatorik] Unterschiedliche Varianten
> (1) Mit Berücksichtigung der Anordnung, mit Zurücklegen: 
> $n^k$
> 
>(2) Mit Berücksichtigung der Anordnung, ohne Zurücklegen:
>$n*(n-1)*...*(n-k)+1$
>
>(3) Ohne Berücksichtigung der Anordnung, ohne Zurücklegen:
>$\binom{n}{k}=\left( \frac{n*(n-1)*\dots*(n-k+1)}{k!} \right)$


Für (3) gilt: 
$$
n=4;k=2\\ \\
\binom{4}{2}=\frac{4*3}{2*1}=6
$$

> Mit Zurücklegen ohne Berücksichtigung der Anordnung sind nicht Prüfungsrelevant!!


> [!Binomialkoeffizient] Rechenregeln für Binomialkoeefizienten
> (1) $\binom{n}{0}=\binom{n}{n} = 1, \binom{n}{1}=1$
> (2) $\binom{n}{k}=\binom{n}{n-k}$
> (3) $\binom{n}{k}=\frac{n!}{k!*(n-k)!}$

# 8 Bedinge Wahrscheinlichkeit
Man nehme eine Fläche S und gibt zwei überschneidende Mengen A und B drauf. 
Wenn ich weiß, dass ich in der Menge B bin, wie Wahrscheinlich ist es, dass ich gleichzeitig in der Menge A bin?
**Formel** Bedingte Wahrscheinlichkeit
$$
P(A|B)=\frac{P(A \cap B)}{P(B)}
$$


> [!Multiplikationssatz] Multiplikationssatz
> $$P(A \cap B)=P(A|B)*P(B)$$


## 8.1 Satz der vollständigen Wahrscheinlichkeit

$$
P(A)=\sum_{i=1}^nP(A|B_{i})*P(B_{i})
$$

