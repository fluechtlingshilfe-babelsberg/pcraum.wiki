# Firewall
Die Firewall bietet einen Proxy an, über den die Clients surfen können. Dabei werden die URLs durch einen URL-Filter gefiltert.

## Setup
Wir verwenden die IPCop Linux Distribution (http://www.ipcop.org/)

Die Installation ist soweit selbserklährend. Bei den Netzwerkarten muss man wissen, dass die Rote-Schnittstelle, die externe und die Grüne die Interne ist.

## Konfiguration
IPCop kann über ein Webinterface auf der Grünen Schnittelle konfiguriert werden. Am Besten nutzt man also eine VM die mit dem pxe Netzwerk verbunden ist. 

Url: `https://192.168.101.254:8443` Nutzername: `admin`

Jetzt muss der Web-Proxy und der URL-Filter konfiguriert werden.