---
tags:
  - WS2026
  - Statistik
flashcards:
  q-6v93: { nid: 1798272369532, hash: acsd4gai, sync: 2babzg4r }
  q-48qr: { nid: 1798272369594, hash: tzpdzkdk, sync: gmakaii3 }
  q-399e: { nid: 1798272369635, hash: jjxwt6q8, sync: 4iqhmbcf }
---
# 4 Indexzahlen

## 4.1 Einfacher Preisindex
$$
P_t = \frac{p_t}{p_0}*100
$$
Was man bei einem einfachen Preisindex machen muss, ist jedenfalls die Basis zu wählen. Diese ist dann p_0.

Damit kann man einfache Preisentwicklungen gut darstellen.

## 4.2 Aggregierte Preisindizes
Um dann aber mehrere Preisindizes von mehreren Gütern effizient betrachten zu können, verwendet man den aggregierten Index.
$$
P_t=\frac{\sum_{i=1}^{k}{P_{ti}}}{\sum_{i=1}^{k}{P_{0i}}}*100
$$

i steht für die entsprechende Ware. 

Dabei handelt es sich aber um einen nicht gewichteten Preisindex. 
Um diese zu gewichten, müssen die Mengen der einzelnen Güter, welche Verkauft und gekauft werden, heranziehen. 

**Laspeyres-Preisindex / gewichteter Preisindex**
$$
P_t^L = \frac{\sum_{i=1}^k{p_{ti}*q_{0i}}}{\sum_{i=1}^k{p_{0i}*q_{0i}}}*100
$$

Anhand dieses Index, kann ich die Veränderung des Preisindizes ermitteln. 

Was ermittelt der Laspeyres - Preisindex? :: Vergleicht Grundsätzlich die Preisveränderung bei der gleichen Menge vom Grundjahr. 
^q-6v93

Der Paasche Index ist grundsätzlich derselbe, aber jetzt nehmen wir von jedem Produkt, die Gewichte vom Berichtsjahr. 

Was ist der Unterschied zwischen Laspeyres und Paasche? :: Laspeyres verwendet bei der Menge der Güter immer das Basisjahr, wobei Paasche das aktuelle Jahr verwendet. 
^q-48qr

- **Laspeyres:** verwendet die **Mengen des Basisjahres** q0q_0
- **Paasche:** verwendet die **Mengen des aktuellen Jahres** q1​

Vorteile sind:
* Bildet das aktuelle Konsumverhalten besser ab
* Wenn ein Produkt teurer wird, und Menschen deswegen weniger kaufen, wird das im Paasche Index abgebildet
* Es ist eine realistischere Darstellung, was die tatsächlichen Ausgaben beeinflusst. 

Was ist ein Vorteil des Paasche Index? :: Bildet das aktuelle Konsumverhalten besser ab, wenn ein Produkt teurer wird, und Menschen deswegen weniger kaufen, wird das auch abgebildet.
^q-399e

Weil hier aber jedes Mal die Mengen neu erheben muss, ist es aufwendiger als den Laspeyres Index zu verwenden.

## 4.3 Mengenindizes

## 4.4 Verbraucherpreisindex
Wie kommen wir zum Wert der Inflationsrate. 

Folie 222 -> Sollten wir gut nachrechnen und verstehen können. 

Der Preisindex gibt ein Gefühl, wie eine Preissituation sich Monat für Monat verändert. 

```mermaid

timeline

    title VPI

    2025 Okt : 166,3
    2025 Nov : 167,1

    2026 Okt : 175,8
    2026 Nov : 176,9
```
$$
\frac{175,8}{166,3} = 1,057
$$
$$
\frac{176,9}{167,1}=1,059
$$
VPI im Oktober 26 ist damit 5,7% gegenüber dem Jahr zuvor. 
Im November ist dieser gestiegen auf 5,9%. 
# 5 Korrelation und Kausalität
## 5.1 Die Kovarianz
Die Kovarianz ist die gemeinsame Streuung von x und y. 
$$
s_{xy}=\frac{1}{n}\sum_{i=1}^{n}(x_i-\bar x)(y_i-\bar y)
$$

Diese beschreibt die durchschnittliche Ausrichtung der Datenpunkte. 
Wenn sowohl $\bar x$ als auch $\bar y$ positive Werte sind, oder beides negative Werte sind, erhaltet man ein positives Ergebnis. 

(+ mal + = + und - mal - = +)

## 5.2 Der Korrelationskoeefizient
Die Kovarianz misst die Größe des Zusammenhangs zwischen zwei Variablen. Jedoch hängt sie von der Skalierung beider Variablen ab. 

Um diesen Zusammenhang zu relativieren, müssen wir diesen normieren. 

$$
r_{xy}=\frac{s_{xy}}{s_x*s_y} = \frac{\sum_{i=1}^{n}(x_i-\bar x)(y_i-\bar y)}{\sqrt{\sum_{i=1}^{n}(x_i-\bar x)^2}*\sqrt{\sum_{i=1}^{n}(y_i-\bar y)^2}}
$$
Verkürzung:
$$
r_{xy}=\frac{\sum_{i=1}^n{x_iy_i - n\bar x  \bar y}}{\sqrt{\sum_{i=1}^{n}{x_i^2-n\bar x^2}}*{\sqrt{\sum_{i=1}^{n}{y_i^2-n\bar y^2}}}}
$$


> [!Eigenschaften] Eigenschaften des Korrelationskoeffizienten
> 1) -1 <= r_xy <= +1
> 2) r_xy = r_yx
> 3) Liegen alle Datenpunkte auf einer Geraden, deren Steigung positiv ist, ist r_xy = 1


![[Pasted image 20261008204055.png]]

## 5.3 Korrelation und Kausalität

Beispiel 5.2 im Buch anschauen
Im Test möchte er auch die Richtung haben. 
Gegensinnig und Gleichsinnig?
Unsinnig

Noch bevor wir anfangen zu rechnen, müssen wir uns Gedanken machen, ob der Zusammenhang Kausal ist. 


Im Beispiel, verändern wir die Tabelle auf Qualitative Werte. (Dow Jones ist hier qualitativ).
Jetzt kann ich damit rechnen, also haben wir jetzt nominelle Größen.

Als Korrelationskoeffizient ergibt das Beispiel fast 40%. 
Da aber kein sachlicher Zusammenhang erkennbar ist, aber scheinbar ein recht hoher Korrelationskoeffizient vorliegt, spricht man auch von Scheinkorrelation. 


