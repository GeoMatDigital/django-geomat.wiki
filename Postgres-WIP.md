Postgres mit Hilfe von Docker starten, damit es von lokalen Prozessen auf dem System nutzbar ist. WIP.

```docker run --name geomat-postgres -e POSTGRES_USER=postgres -d -p 5432:5432 postgres```