Source: https://www.9kw.eu/api.html#apigeneral-tab

## Method: ServerCheck
Gibt den Status des Servers zurück. Darunter, wie die Queues befüllt sind (ohne weitere Angabe, was deren Bedeutung ist), wie viele Worker (aktive Benutzer) es gibt, wie viele Captchas gerade bearbeitet werden (inwork).

* Implementiert in: `ServerStatus J9kwServer.serverStatus();`
* Ausgabe: `ServerStatus{worker=28, inwork=30, queue=7, queue1=2, queue2=5, useronline=28}`