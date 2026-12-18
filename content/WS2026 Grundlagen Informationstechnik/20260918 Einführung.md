---
Tags:
  - WS2026
  - GLIT
---
# Grundkonzepte der Kryptographie
**Symmetrische Verschlüsselung:**
Verschlüsselung: 
$$
c(T) = T'  \wedge:c(T')=T
$$
Verkürzung davon:
$$
c(c(T))=T
$$
c = geheimer Schlüssel

Bei der Symmetrischen Verschlüsselung habe ich das Problem, dass ich den Code auch übertragen muss. 

**Asymmetrische Verschlüsselung:**
Zwei Schlüssel = Ö;P
$$
Ö,P\Rightarrow P(T)=T' \wedge: Ö(T')=T
$$
Ö ist der Öffentliche Schlüssel
P ist der private Schlüssel

Alice schickt Bob etwas verschlüsselt. 
Mit welchem Schlüssel würde sie diese Nachricht verschlüsseln. 
In diesem Fall müsste sie es mit dem öffentlichen Schlüssel von Bob verschlüsseln, damit Bob es mit seinem Privaten öffnen kann. 
```mermaid 
---

config:

  layout: fixed

---

flowchart LR

    A["A"] -- T' --> B("B")

    n1@{ label: "B^Ö(T) = T'" }

    n2@{ label: "B^P(T') = T" }

  

    n1@{ shape: text}

    n2@{ shape: text}
    
```

Wie kommen sie zu dem Schlüssel: man fragt quasi danach, oder man beobachtet, einfaches Passwort. 
Man kann auch den Schlüssel erraten. - Brute Force. 
Schauen, was es war, bevor es verschlüsselt wurde, damit der Code geknackt werden kann. 

Wie kommt Alice zu dem Ö-Schlüssel:
1. Alice geht ins Internet und holt sich den Schlüssel
2. Jemand löscht den Schlüssel zuvor raus, und gibt seinen eigenen hinein. 
3. Der Hacker nimmt das und entschlüsselt die Antwort wieder, macht aber gleichzeitig eine Verschlüsselung in dem Ö-Schlüssel von Bob. 
4. Und schickt ihn an Bob damit es sich nicht auffällt. 

Wie kann man das umgehen?
Beispiel: 
HashWert = Worte oder Dokumente umwandeln in eine Eindeutige Zahl. 
Das Hashverfahren führt zu einem Hashwert. Dieses ist der Fingerabdruck eines Dokumentes etc. 

Es gibt unendlich viele Texte aber nur endlich viele Hash-Ergebnisse. 
Deswegen muss man die Hash-Verschlüsselung so machen, dass die Wahrscheinlichkeit, dass zwei Texte dieselbe Zahl ergeben, gegen null geht. 

Ich kann vom Hash zwar nicht zurückgehen, aber indem ich den Hash mitschicke, kann ich den öffentlichen Key überprüfen. 

Der öffentliche Schlüssel, der geschickt werden soll, wird gehashed. 
Mit dem privaten Schlüssel von A_TRUST wird dieser Schlüssel privat gehashed. Damit können wir überprüfen, ob das ganze von A_TRUST kommt. 
B_ö- Z (gehashed)
A_TRUST_p(Z) = Z' (digitale Signatur)

Alice bekommt B_ö und Z'. 
A_TRUST_ö(Z') = Z. 
Dann rechnet sie nochmal den Hash-Wert von B_ö. 
Wenn das dasselbe ist wie Z dann ist unterwegs nichts geändert. 



Man holt sich also von einer Zertifizierungsstellen alle notwendigen öffentlichen Schlüssel. 


Schlüssel sind RSA verfahren. Dabei verwendet man Primzahlen. Nimmt man zwei Primzahlen und multipliziert man das, findet man nicht so leicht heraus, aus welchen Primzahlen diese bestehen. 
Dadurch ist es nachvollziehbar ohne das ein Muster entsteht. 

**Asymmetrie** verwendet man um symmetrische Schlüssel auszutauschen. 

