## Portable Version
Für einen ersten Test der Anwendung gibt es ein vollständiges Paket mit einer portable PostgreSql Datenbank, dem Webserver Jetty und der installierten Anwendung. 
Dieses kann unter den aktuellen Versionen von Windows ausgeführt werden.
Ein vorgefertigtes Paket für Linux ist nicht vorhanden.

Das Paket kann in den [Releases](https://github.com/FJuette/Dienstleistungsstundenabrechnung/releases) (Portable.Dls.Server.zip) heruntergeladen.

### Start des Systems 
In dem Paket finden sich 3 *.bat Dateien.
* Die `Start Complete Server.bat` startet erst den PostgreSql Server und anschließend den Webserver.
* Die `Start Database.bat` startet nur den PostgreSql Server
* Die `Start Webserver.bat` startet Jetty mit der enthaltenen Anwendung

Normalerweise wird nur die `Start Complete Server.bat` benötigt, die anderen dienen nur dem manuellen start eines dieser Dienste.

Für einen produktiven Einsatz ist diese Version nicht zu empfehlen.