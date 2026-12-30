# Foliensatz 1 - Grundkonzepte
Symmetrische vs Asymetrische Verschlüsselung

Bei einer Symmetrischen Verschlüsselung ist die Verschlüsselung und Entschlüsselung mit demselben Schlüssel möglich / vorgesehen. 

$$
c(T)=T'\wedge : c(T')=T
$$

Da ich aber bei einer Symmetrischen Verschlüsselung den Code zu einem Zeitpunkt auch übertragen muss, ist der Datenschutz für viele Fälle nicht ausreichend Gewährleistet.

Bei einer Asymmetrischen Verschlüsselung braucht es einen Öffentlichen und einen Privaten Schlüssel. 

Um zu verhindern, dass der Öffentliche Key aus dem Internet entnommen und für ungute Sachen verwendet wird, wird auch ein HashWert verschickt. Das Hashverfahren ergibt aus einem Text nur einen bestimmten HashWert. Quasi der Fingerabdruck des zu übermittelten. 

Vom Hash kann man, stand heute, nicht zum Dokument zurückgehen, aber den öffentlichen Key überprüfen. 

Beispiel: 
A bekommt von B den öffentlichen Schlüssel und den mit dem privaten Schlüssel verschlüsselten HashWert von dem öffentlichen Schlüssel.
Mit dem öffentlichen Schlüssel kann A den Hashwert erhalten und mit dem Hashverfahren nachrechnen. 
Wenn diese übereinstimmen, wurden die Daten nicht geändert. 

Oftmals wird das Verfahren auch verwendet um Symmetrische Schlüssel sicher austauschen zu können. 

