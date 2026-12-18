---
tags:
  - WS2026
  - GLIT
---
Wie kann ich die Bedeutung von Wörtern einfangen und einem Computer beibringen. Wörter haben mehrere Bedeutungen. Ein Wort "Artikel" in eine Zahl umwandeln. 
Wir verwenden hier mehrere Zahlen - die unterschiedliche Bedeutungen und Kategorien haben. Die erste Zahl ist vielleicht die Sprache, die zweite welche Art von etc...
Lernen aus Muster über Erfahrung und viel Training. Wir sagen der KI quasi, sie soll sich die Nachbarwörter anschauen und untersuchen welche Zusammehänge sich bilden. 
Üblicherweise wird das mit 32 bit kodiert (2 hoch 23 = ungefähr 4 Mrd.) pro Position und wir haben tausende Positiontn. Mathemathisch gesehen schreiben wir das in Vektoren. 


Ganz zu Beginn sind alle Wörter zufällige Vektoren. 
Dann nimmt man einen Satz und gleicht die beiden Vektoren etwas miteinander ab.
Über Millionen von Texten wird jedes Wort ständig seine Position verändern und sich an das angleichen.
In unterschiedlichen Sprachen müssen ähnliche Wörter in einem ähnlichen Kontext vorkommen.

LLM's können gar nicht ohne Bedeutung übersetzen, sie haben nur die Bedeutung. 
Die Addition aus den unterschiedlichen Vektoren können oder sollten auf einen zusammenschließenden Wert haben. Wenn ich etwas suche, nimmt die KI einen Satz und gibt ihnen Bedeutungsvektoren. KI zerlegt das in Teile, welche sich auch überschneiden (Chunks), und gibt ihnen einen Vektor. Dazu gibt es dann einen Prompt / eine Frage. Dieser Prompt wird auch in einen Vektor zerlegt, und sucht dazu Vektoren welche ähnlich sind. KI kann dann die ähnlichsten Inhalte wählen und den Output mit diesen Ergebnissen versehen. Mit Bedeutung müssen wir nicht genau den Vektor treffen. 

World Modells versuchen ganze Konzepte in einen Vektor zu pressen. 
Alle Ideen dazu kommen in einen Vektor hinein. Diese werden nicht mit Texten sondern mit Videos und Physischen Grundregeln geregelt. 

LLM's würden jedes Detail sich überlegen und versuchen zu erkennen was danach kommt. Welt Modelle denken strategisch, wir als Software-Entwickler haben das Problem, dass die KI irgendwann super Strategisch wird. 
Welt Modelle können das - strategische Entscheidungen treffen. 

Wie versteht man einen Satz, in einem ganzen Kontext. "Die Brille passt nicht in die Hülle, weil sie zu groß ist. Die Brille passt nicht in die Hülle, weil sie zu klein ist.". Bisher waren unsere Ansätze, dass jedes Wort mit siener unmittelbaren Umgebung etwas zu tun hat. "Attention is all you need" - Basis für alle LLM's. Grundidee ist, damit wir verstehen welche Bedeutung jedes Wort im Satz hat, muss man verstehen welches der Wörter im Kontext die größte Bedeutung hat. 

Ich stelle jetzt fest, welches Wort die größte Bedeutung für "sie" hat. Hier ist es die Brille zu 0,7. Der Artikel die ist 0,01. So weißt man für jedes Wort eine Wahrscheinlichkeit zu, und die höchsten gehen besonders stark in die Interpretation. 

Beispiel:
Brille, Hülle, Sie
1. Embedding
	1. Umwandlung in einen Vektor von allen drei Wörtern. 
2. Man bekommt große Matrizen mit Gewichten. 
	1. Eine Q Matrix, 
	2. Eine K Matrix
	3. Eine Value Matrix
3. Durch den ganzen Trainingszyklus wurden diese angepasst. Nach Mrd. Texten, welche immer weitergeführt wurden, haben sich als Muster gefestigt. 
4. Ich multipliziere jeden Einzelvektoren mit den Matrizen. Es gibt dann einen Query, Key und Value Vektoren für jeden dieser Wörter. 
5. Ich multipliziere dann die Ergebnisse der Q Vektoren mit den Ergebnissen der Key Vektoren. Das Ergebnis ist ein Wert. Alle Wörter miteinander müssen 100% ergeben. Wenn dieser Text, in dieser Reihenfolge kommt, ergeben die gelernten Gewichtsmatrizen dass die Brille die wichtigste ist. Dann werden die drei Value Vektoren jeweils mit ihren Ergebnissen multipliziert und ergeben den Kontextvektor von "sie"

Der Vektor ist nicht komplett anders, aber genug anders um den Kontext abzubilden. 

## LLM Architektur

Viele Gewichte sind nicht gleich gute Qualität. 
Im Englischen haben wir weniger die Zerlegung der einzelnen Gruppen und Tokens als im Deutschen. 

Self Attention ist hochkomplex und stark parallel. 

Word Embeddings sollen durch Operatoren ähnlich werden. Der Vektor ist ähnlich wenn der Winkel klein ist. Wenn die beiden Vektoren von einander wegschauen sind sie sich nicht ähnlich. 

