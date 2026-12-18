---
tags:
  - WS2026
  - GLIT
---
# Grundkonzepte verteilter Systeme
Computer arbeiten in Wahrheit Dinge nacheinander ab. Sogar bei einem CPU mit mehreren Prozessen ist es eher sequentiell. Wir reden hier nicht von einem Parallelen System. 

Das Gehirn arbeitetet Parallel. Beweis dafür, ist das wir uns mit chemischen Daten ganz gut auskennen und wie chemische Übergänge zeitlich zusammenhängen. Damit kann man beweisen, dass nicht Neuronen nacheinander arbeiten, sondern alle Parallel. 

Klassische Computer, funktionieren so, indem ich die Aufgaben dafür explizit mathematisch beschreiben kann. 
Kann ich eine Aufgabe nicht mathematisch beschreiben, ist das üblicherweise nicht für einen Computer geeignet. 

Eine AI hat keine 100% Richtigkeitsquote. Das ist auch damit begründbar, dass man keine mathematisch genaue Beschreibungen für alle Fragen stellen kann. Die Forderung eine KI darf keine Fehler machen, ist die Forderung das Menschen keine Fehler machen dürfen. 


**Prüfungsfrage** 
#Prüfungsfrage
Beschreiben Sie folgendes Verfahren: Sie haben eine ausschreibende Stelle, Bundesforster. Die brauchen Drucker. Wir bieten Printer an und wollen daran teilnehmen. Beschreiben Sie wie Christina ein Angebot abgeben kann, welches verschlüsselt ist, weil sie nicht möchte das die Mitbewerber das lesen können. Die Bundesforster möchten sicher gehen, dass es wirklich von dieser Firma kommt, damit dieses Angebot verbindlich ist. (8 Pkt)

**Antwort**: 

| Christina   | BF  |
| ----------- | --- |
| BFö(T) = T' |     |
```mermaid
sequenceDiagram
    participant C as Christina
    participant BF as BF

    Note over C,BF: Public-Key-Verfahren

    C->>BF: Mit BF's öffentlichem Schlüssel verschlüsseln
    Note right of C: BFö(T) = T'

    BF->>BF: Mit BF's privatem Schlüssel entschlüsseln
    Note right of BF: BFp(T') = T

    Note over C: Digitale Signatur

    C->>C: Hash(T) = Z
    C->>C: Mit eigenem privaten Schlüssel signieren
    Note right of C: Cp(Z) = Z'

    C->>BF: Z'

    BF->>BF: Mit Christinas öffentlichem Schlüssel prüfen
    Note right of BF: Cö(Z') = Z

    BF->>BF: Hash(T) = Z
    Note right of BF: Wenn das entschlüsselte Z von BF das     gleiche ist wie das Hash(T) von Z, dann wurde der T     auf dem Weg nicht verändert.
```


## Hash-Table
https://coddy.tech/visualize/de/data-structures/hash-table
