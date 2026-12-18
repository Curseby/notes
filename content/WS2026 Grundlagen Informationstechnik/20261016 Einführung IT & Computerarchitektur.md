---
tags:
  - WS2026
  - GLIT
---
Wenn ich Bilder habe, die ich abspeichern möchte und da die Pixel nehme, dann brauche ich für ein Schwarz Weiß Bilder pro Pixel einen Bit (1 ist Weiß, 0 ist Schwarz)

Problem ist, wenn ich eine Farbe haben möchte. Eine Farbe kann in jeder beliebigen Form Schwingen. 

Wie viele Pixel benötige, um Farben korrekt abzuspeichern. Wenn man mit 4 Farben arbeitet, reichen uns 2 Bit (00, 01, 10, 11) -> Vier Kombinationen. 

Mit 3 Bit kann ich 8 Farben darstellen = $2^8$
$2^8$ sind 256. Daher benötige ich für Farben 8 Bit. 
In der heutigen Zeit speichern wir Farben mit 24 Bit ab. $2^{24}$

## Beispiel evtl Relevant für den Test
$$
1900 x 1200; \text{20 Bilder-s}^{-1} \\
\text{24 Bit } \\
 \text{Audio 44,2 kHz, 16 Bit, stereo, 300 Sekunden }  \\
 \text{Komprimierung von 1:20 } 
$$

(Ist auch in Folie 21)
$$
\text{Herz entspricht der Einheit } \frac{1}{\text{Sekunde}}\\
24 \text{ Bit }=\text{3 Byte}\\
16\text{ Bit }=\text{2 Byte}\\
\text{Video }\\
1900*1200 = \text{ca. }2.000.000\\
2.000.000*3\text{ Byte }* 20 * s^{-1}*200\text{s}*\frac{1}{20}\\
\text{Gekürzt }\\
6 \text{ MByte} *300 = 1800 \text{ MByte} = 1,8 \text{ GB}
$$

Audio:
$$
\text{Stereo wird mit 2x multipliziert, damit ein Stereo entsteht }  \\
44,2\text{ k*s}^{-1}*2 \text{ Byte }*2*300\text{s}* \frac{1}{20} = \\
44,2*s^{-1}*1*30 =88,4\text{ KByte }*30=\text{etwa 2652 KByte}=\text{ ca. 2,5 MByte}
$$


**Für die Umformung von KByte etc. sind relevant für die Prüfung**


## Zahlensysteme

| Dez (10) | Oct (8) | Hex (16) | BIN (2) |
| -------- | ------- | -------- | ------- |
| 0        | 0       | 0        | 0       |
| 1        | 1       | 1        | 1       |
| 2        | 2       | 2        | 10      |
| 3        | 3       | 3        | 11      |
| 4        | 4       | 4        |         |
| 5        | 5       | 5        |         |
| 6        | 6       | 6        |         |
| 7        | 7       | 7        |         |
| 8        | 10      | 8        |         |
| 9        | 11      | 9        |         |
| 10       | 12      | A        |         |
| 11       | 13      | B        |         |
| 12       | 14      | C        |         |
| 13       | 15      | D        |         |
| 14       | 16      | E        |         |
| 15       | 17      | F        |         |
| 16       | 20      | 10       |         |
| ..       | ..      | ...      |         |

$$
S_{1}*B^0+s_{2}*B^1+\dots + s_{n}*B^{n-1} \\
$$

oder auch:
$$
\sum_{i=1}^n s_{n}*B^{n-1}
$$

$$
(3b)_{16}=b*16^0+3*16^1=11+48=(59)_{10}
$$
$$
(1011)_{2}=1*2^0+1*2^1+0*2^2+1*2^3=1+2+0+8 = (11)_{10}
$$
## Von 10 auf andere Systeme

$$
(11)_{10}=()_{2}
\\
11 \text{ mod }2 = 1
\\
5 \text{ mod }2 = 1\\
2 \text{ mod }2 = 0\\
1 \text{ mod }2 = 1\\
(1011)_{2}
$$
$$
59 ||16=11\\
3 ||16=3\\
0\\
(3b)_{16}
$$

