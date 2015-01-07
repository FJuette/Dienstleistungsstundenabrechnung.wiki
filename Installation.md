# Benötigte Software
Als relationales Datenbankmanagementsystem wird PostgreSql (http://www.postgresql.org/) empfohlen, da der JDBC-Treiber hierfür schon hinterlegt ist.
Eine Datenbank (Vorschlag für den Namen ist DlsVerwaltung) und ein Benutzer für die Datenbank müssen ebenfalls angelegt werden.
Als Webserver wird Tomcat ab Version 7 (http://tomcat.apache.org/) oder Jetty in der aktuellen Version benötigt.

# Einspielen der Anwendung in den Webserver
Benötigt wird die .war Datei aus dem letzten [Releases](https://github.com/FJuette/Dienstleistungsstundenabrechnung/releases). Diese muss in den **webapps**-Ordner des Webserver gelegt werden.
Das bereitstellen der Anwendung erfolgt dann beim start des Servers. 
Der Tomcat bietet auch ein Deployment über die Admintools an.

Vor dem ersten Start müssen noch 2 Dateien in dem Paket angepasst werden.
Dazu die *.war-Datei mit 7Zip öffnen und in den Unterordner **\WEB-INF\classes** navigieren.
Aus 7-Zip können die Dateien direkt geöffnet werden und werden ebenfalls im Anschluss wieder in dem Paket gespeichert.
In der "hibernate.cfg.xml" und "shiro.ini" müssen die Parameter für die Datenbank angepasst werden:

## Shiro Parameter
* `ds.serverName = localhost`
* `ds.portNumber = 5432`
* `ds.user = postgres`
* `ds.password = passwort`
* `ds.databaseName = DlsVerwaltung`

## Hibernate Parameter
* `<property name="hibernate.connection.url">jdbc:postgresql://localhost:5432/DlsVerwaltung</property>`
* `<property name="hibernate.connection.username">postgres</property>`
* `<property name="hibernate.connection.password">passwort</property>`

# Starten der Anwendung
Im Anschluss an die Konfiguration kann der Webserver gestartet werden.
In der Standardkonfiguration kann anschließend die Seite unter "http://localhost:8080/Dienstleistungsstundenabrechnung/" aufgerufen werden.