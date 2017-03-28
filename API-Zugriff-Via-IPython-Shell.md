In diesem Artikel geht es hauptsächlich darum wie man im Docker-Environment, unter Windows, simple mit IPython auf die API zugreifen kann.

## Der Anfang
Zunächste sollte gesagt sein, dass vorrausgesetzt wird, dass sowohl der App-Container als auch der Datenabnk-Container läuft und keine Fehler im vorhinein produziert.

Möchte nun beginnen mit der IPython-Shell zu arbeiten, begibt man sich zunächst via CmandPrompt in das Arbeitsverzweichnis (z.B. C:\Users\<username>\django-geomat ) und setzt mit folgendem Befehl die Umgebungsvariablen für die Docker-Container : 
```
@FOR /f "tokens=*" %i IN ('docker-machine env geomat') DO @%i
```
Nun weiß docker auch in diesem Verzeichnis alles über unsere Container.

## Die APP-Container-ID
Würden wir nun eine Sehll starten, hätte die Shell keine Verbindung zu Datenbank und wirft einen : 
``` OperationalError: [...] ```
deshalb erschaffen wir ein verbindung zwischen Datenbank-Container und App-Container.
Dafür brauchen wir zunächst die Container-ID unserer App; diese bekommen wir durch : 
``` 
docker ps
```
Das Ergebnis sollte in etwas so aussehen : 
```
docker ps
CONTAINER ID        IMAGE                        COMMAND                  CREATED             STATUS             
PORTS                   NAMES
[...]
12345678abcd        djangogeomat_django          "/entrypoint.sh/star"    4 days ago          Up About an Hour
[...]
0987654321de        djangogeomat_postgres        "/docker-entrypoint.s"   ..........          .................

```
Der erste angezeigte Container ist der App-Container, der zweite der Datenbank-Container.

## Verbindung zwischen den Containern herstellen
Da wir nun die ID unseres Containers wissen können wir nun in diesem eine Bash öffnen und die Umgebungsvariablen der Datenbank initialisieren : 
```
docker exec -it <container ID> bash
```

Hier bei ist <container ID> die ID des APP-Containers : 12345678abcd .
Also : 
```
docker exec -it 12345678abcd bash
```
Das Ergebnis wird ungefähr so aussehen : 
```
docker exec -it 12345678abcd bash
root@12345678abcd:/app#
```
Hier initialisieren wir die Datenbank Variablen : 
```
docker exec -it 12345678abcd bash
root@12345678abcd:/app#export DATABASE_URL=postgres://$POSTGRES_USER:$POSTGRES_PASSWORD@postgres:5432/$POSTGRES_USER

```
Nun ist alles dafür bereit die IPython Shell zu starten.

## IPython starten
Dazu ist nur noch ein Befehl nötig, was dann wie folgt aussieht : 
```
docker exec -it 12345678abcd bash
root@12345678abcd:/app#export DATABASE_URL=postgres://$POSTGRES_USER:$POSTGRES_PASSWORD@postgres:5432/$POSTGRES_USER
root@12345678abcd:/app#python manage.py shell_plus --ipython
```
IPython importiert sofort alle Module die in dem Projekt schon vorhanden sind , inklusive aller Klassen die schon definiert wurden.
![IPython Snippet](https://github.com/chgad/Chgad-s-ambiguous-Journey/blob/master/IPython_Sniptt.JPG)
