# Codena Pilot – Begleitdateien (pilot-20261217)

Alles, was die Deployment-Maschine neben den vier Images braucht. Images und Stand: Commit `c338c96`,
Datenmodell 2.27.0, Migrationen bis `0067` (laufen beim ersten Start automatisch).

Das Produkt hieß bis 25.11.2026 Doctus. **Bestehende Installation? Läuft dort schon Codena, nur den Abschnitt
„Update einer Codena-Installation“ ausführen; läuft noch Doctus, nur „Umstieg von Doctus“** – nie den Ablauf für eine
Neuinstallation.

| Datei | Zweck |
|---|---|
| `docker-compose.yml`, `docker-compose.gpu.yml` | Dienste; die GPU-Datei gibt Ollama die Grafikkarten |
| `.env.example` | Vorlage der Einstellungen (nie eine ausgefüllte `.env` einchecken) |
| `config/features.json` | Funktionsschalter |
| `pull-images.sh` | Die vier Images (Backend, Parser, Frontend, Datenbank) aus `ghcr.io` ziehen und lokal benennen |
| `migrate-to-codena.sh` | Einmaliger Umstieg einer bestehenden Doctus-Installation, ohne Daten oder Einstellungen zu verlieren |
| `setup-env.sh` | `.env` einmalig für den Pilot erzeugen (GPU, `qwen3-coder:30b`, 64k, 3 parallel) |
| `generate_diagnostics.py` | Diagnosepaket bei Problemen |
| `test-remote-inference.sh`, `check_remote_inference.py` | Nur für einen getrennten Modellserver |

## Update einer Codena-Installation

Für eine Installation, auf der `migrate-to-codena.sh` schon gelaufen ist (zuletzt `pilot-20261205`). Daten, `.env`,
Lizenz und Einstellungen bleiben erhalten. **Dieser Stand ändert die Datenbank** (Migrationen `0060`–`0067`, laufen beim
Start automatisch) und **tauscht das Datenbank-Image**: statt `pgvector/pgvector:0.8.6` läuft das eigene `codena-db`
(pgvector 0.8.7, PostgreSQL 16 mit aktuellen Debian-Sicherheitskorrekturen) auf demselben Datenordner. Deshalb vorher
ein Datenbank-Backup. Ausfallzeit: wenige Minuten.

```sh
cd ~/doctus                                          # Installationsordner mit .env und data/
cp .env /sicherer/ort/codena.env.vor-pilot-20261217
docker exec codena-db sh -c 'pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB"' | gzip > ~/codena-db-vor-pilot-20261217.sql.gz
ls -lh ~/codena-db-vor-pilot-20261217.sql.gz        # darf nicht wenige Bytes groß sein
git pull

docker login ghcr.io -u maxdedecke                  # Passwort: Lese-Token
./pull-images.sh                                     # jetzt vier Images, auch codena-db
docker logout ghcr.io
docker compose pull redis                            # Valkey mit neuem Digest (Docker Hub)

sed -i 's/^CODENA_VERSION=.*/CODENA_VERSION=pilot-20261217/' .env
docker compose up -d --no-build
docker exec codena-db sh -c 'psql -tA -U "$POSTGRES_USER" "$POSTGRES_DB" -c "select version_num from alembic_version"'   # 0067_answer_themes
docker exec codena-db sh -c 'psql -tA -U "$POSTGRES_USER" "$POSTGRES_DB" -c "select extversion from pg_extension where extname = '"'"'vector'"'"'"'      # 0.8.7
curl -sS --noproxy '*' http://localhost:8000/version   # git_sha beginnt mit c338c96
curl -sS --noproxy '*' http://localhost:8000/license/status   # "state":"valid", "valid_until":"2027-01-31"
```

Die Lizenz liegt in der Datenbank und gilt weiter; ein erneuter Upload ist nicht nötig. Danach im Browser anmelden
und einmal mit **Strg+Shift+R** neu laden (neues Tab-Symbol, neue Oberfläche).

**Nach dem Update einmal neu indizieren:** die Git-Quelle (Syncope) über **Neu indizieren**. Erst dann kennt Codena die
Datenbankherkunft aus den JPA-Abbildungen. Vorher in `ollama ps` prüfen, dass die GPU frei ist. Das Symbol der eigenen
Confluence-Instanz erscheint nach dem nächsten Sync von selbst.

Neu in diesem Stand, mit Folgen für den Betrieb:

- **Chat überarbeitet:** Eingabeleiste mit einem „+“ für Dateien, Wissensquelle, Topics und gespeicherte Abfragen,
  kompakte Quellenreihe mit Codevorschau, Arbeitsschritte als schmale Live-Zeile, Mitscrollen wie gewohnt aus anderen
  Chats. Die Projektauswahl oben links hat eine Suche und zeigt Projekte mit ihrer Farbe.
- **Rückmeldungen aus dem Pilot:** manuelle Links zeigen auf eine Stelle, Treffer sind lesbarer, Öffnen-Symbole an
  Treffern, Chat-Filter „alle außer“.
- **Datenbank und Batch:** DB2-Schema aus DDL, `db2look` und DCLGEN mit Spaltenzugriffen aus eingebettetem SQL und
  JPA-Abbildung; Job-Scheduler-Exporte (Control-M, IBM Workload Scheduler, Automic, CA-7) mit Zeitplan und JCL-Bezug.
  Beides erscheint im Chat als Beleg.
- **Weitere Sprachen:** IBM HLASM-Assembler; BS2000 mit openUTM, KDCDEF, SDF-/ISP-Prozeduren und ASSEMBH.
- **Git aus einer Kopie:** ein auf den Server kopiertes Repository (Mirror, Klon oder Bundle unter dem überwachten
  Ordner) lässt sich als Git-Quelle anlegen, ohne Zugang zum Git-Server.
- **Auswertung der Antworten** (Dashboard, Themen der Fragen, Lücken-Arbeitsliste, ohne Personenbezug): ist aus, bis
  ein Admin sie im Konfigurationsdialog einschaltet. Nicht-Admins brauchen dafür das neue Recht „Auswertung“.
- **Teams-Bot:** im Image enthalten, aber aus (`CODENA_TEAMS_BOT_ENABLED` leer). Asana und OpenProject als
  Wissensquellen sind im Image enthalten, in diesem Pilot aber nicht freigeschaltet (`config/features.json`).
- **Sicherheit:** Python 3.13, Node 24, behobene Schwachstellen mit verfügbarem Fix, eigenes Datenbank-Image.

**Zurück** geht nur mit dem Datenbank-Backup, weil das alte Backend die neuen Migrationen nicht kennt. Dabei kommt auch
das alte Datenbank-Image zurück:

```sh
docker compose down
git checkout c9c5317 -- docker-compose.yml docker-compose.gpu.yml   # Compose-Stand von pilot-20261205
sed -i 's/^CODENA_VERSION=.*/CODENA_VERSION=pilot-20261205/' .env
docker compose up -d db && sleep 5
docker exec codena-db sh -c 'dropdb -U "$POSTGRES_USER" "$POSTGRES_DB" && createdb -U "$POSTGRES_USER" "$POSTGRES_DB"'
gunzip -c ~/codena-db-vor-pilot-20261217.sql.gz | docker exec -i codena-db sh -c 'psql -q -U "$POSTGRES_USER" "$POSTGRES_DB"'
docker compose up -d --no-build
```

## Ollama 0.40.21 und Qwen4 ausprobieren

Dieser Stand hebt nur den Ollama-Dienst von 0.30.7 auf **0.40.21** (erst ab dieser Version läuft Qwen4) und setzt
`OLLAMA_NO_CLOUD=1`. Codena-Images, Datenbank, `.env` und Lizenz bleiben unverändert, ein Backup ist nicht nötig.
Ausfallzeit: Chat und Einbettungen etwa eine Minute (Neustart von Ollama, erstes Laden der Modelle).

Vorab lokal geprüft (09.12.2026):
- Codenas Fähigkeitsprüfung (Werkzeuge, Argumente, Ergebnisnutzung, Streaming, Denken) ergibt mit 0.30.7 und
  0.40.21 dasselbe Ergebnis.
- bge-m3 liefert dieselben Vektoren, neu einbetten ist nicht nötig.
- Vorhandene Modelle bleiben erhalten, und der Rückweg auf 0.30.7 funktioniert.

### 1. Ollama aktualisieren

```sh
cd ~/doctus
grep -n "image:" docker-compose.proxy.yml           # darf beim Dienst ollama KEIN eigenes image: haben (sonst entfernen)
git pull
docker compose config ollama | grep -E "image:|OLLAMA_NO_CLOUD"
#   image: ollama/ollama:0.40.21@sha256:8079c3b9ed3c…
#   OLLAMA_NO_CLOUD: "1"
docker compose pull ollama
docker compose up -d --no-build ollama
docker exec -e OLLAMA_HOST=127.0.0.1:11434 codena-ollama ollama --version   # ollama version is 0.40.21
docker exec -e OLLAMA_HOST=127.0.0.1:11434 codena-ollama ollama list        # qwen3-coder:30b und bge-m3 weiter da
```

Danach in Codena eine Chatfrage mit dem bisherigen Profil stellen und mit `ollama ps` prüfen, dass `PROCESSOR`
weiter „100% GPU“ zeigt (siehe „Prüfen“). Ollama legt unter `data/ollama/models` neu `manifests-v2/` und
`metadata/` an. Das ist gewollt, der alte Index bleibt daneben unverändert.

**`OLLAMA_NO_CLOUD=1`: Zu tun ist nichts.** Die Variable steht ab diesem Stand in `docker-compose.yml`.
- **Warum:** Ab 0.40 fragt Ollama beim Start von sich aus ollama.com nach Modellempfehlungen und Cloud-Modellen. Hinter
  dem Proxy führt das zu Warnungen im Log und zu Verbindungen nach außen in den Proxy-Protokollen. Mit der Variable
  unterbleibt das, und Cloud-Modelle (`…:cloud`) sowie die Websuche sind abgeschaltet.
- **Was sie nicht abschaltet:** Modelle ziehen funktioniert weiter, aus der Ollama-Bibliothek ebenso wie von `hf.co`
  (beides geprüft).
- **Wann sie zusätzlich gesetzt werden muss:** nur, wenn Ollama außerhalb dieser Compose-Datei läuft, etwa auf einem
  zweiten Rechner oder per eigenem `docker run`. Dort `-e OLLAMA_NO_CLOUD=1` ergänzen. Steht sie zusätzlich in
  `docker-compose.proxy.yml`, schadet das nicht.

Kontrolle:

```sh
docker exec codena-ollama env | grep OLLAMA_NO_CLOUD             # OLLAMA_NO_CLOUD=1
docker logs codena-ollama 2>&1 | grep -E "level=(WARN|ERROR)" | grep -c ollama.com   # 0
```

### 2. Variante wählen

Die Karten haben zusammen 40 GB (24 + 16). Qwen3-Coder belegt bei 64k und drei Anfragen rund 31 GB, deshalb passt
Qwen4 nur allein daneben. Ollama entlädt beim Wechsel das jeweils andere Modell, und jeder Wechsel kostet rund eine
Minute Ladezeit. Am besten testen, wenn sonst niemand chattet.

| Variante | Größe | Bemerkung |
|---|---|---|
| `UD-Q3_K_XL` (unsloth) | 30,9 GB | **empfohlen**, lässt Platz für bge-m3 und den Kontext |
| `UD-Q4_K_M` (unsloth) | 35,2 GB | knapp, nur mit kleinem Kontext; danach `ollama ps` prüfen |
| `qwen4:35b-a3b` (Ollama-Bibliothek) | 37,0 GB | einfachster Weg, aber die größte Variante (Q4_K_M plus Bildteil) |

Den Speicherbedarf des Kontexts bei Qwen4 habe ich nicht gemessen. Er steht nach dem Start in `ollama ps` und
`nvidia-smi`.

### 3. Modell holen

**Direkt mit `ollama pull hf.co/…` geht es bei diesem Repository nicht.** Alle Quantisierungen von
`unsloth/Qwen4-35B-A3B-GGUF` liegen in zwei Teilen (`…-00001-of-00002.gguf`, `…-00002-of-00002.gguf`), und
Hugging Face lehnt den Abruf über Ollama mit dieser Meldung ab:
„This repository only contains sharded GGUF files. Ollama does not yet support pulling sharded GGUF via the registry“.
Deshalb gibt es zwei Wege: Weg A (Ollama-Bibliothek) oder Weg B (beide Teile selbst laden).

**Weg A: aus der Ollama-Bibliothek.** Das geht nur, wenn der Proxy `registry.ollama.ai` durchlässt.

```sh
docker exec -e OLLAMA_HOST=127.0.0.1:11434 codena-ollama ollama pull all-minilm:22m   # 45 MB: Probe, ob die Bibliothek erreichbar ist
docker exec -e OLLAMA_HOST=127.0.0.1:11434 codena-ollama ollama rm all-minilm:22m
docker exec -e OLLAMA_HOST=127.0.0.1:11434 codena-ollama ollama pull qwen4:35b-a3b    # 37 GB
```

Endet die Probe mit einem Fehler, ist die Bibliothek gesperrt: dann Weg B.

**Weg B: beide Teile von Hugging Face laden und Ollama übergeben.** Ollama 0.40.21 setzt die Teile beim Import selbst
zusammen, wenn es den Ordner mit beiden Teilen bekommt. Ein Zusammenführen vorab ist nicht nötig (lokal mit
0.40.21 geprüft). Platzbedarf: rund 31 GB im Home-Verzeichnis für den Download und noch einmal rund 31 GB unter
`data/ollama`. Den freien Platz vorher mit `df -h ~ ~/doctus/data` prüfen.

1. Herunterladen. Bricht der Download ab, denselben Befehl erneut ausführen: `-C -` setzt fort. `curl` nimmt den
   Proxy aus `https_proxy`; ist er in der Shell nicht gesetzt, vorher
   `export https_proxy=<Wert aus docker-compose.proxy.yml>`.

   ```sh
   mkdir -p ~/qwen4-import/UD-Q3_K_XL && cd ~/qwen4-import/UD-Q3_K_XL
   B=https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/resolve/main/UD-Q3_K_XL
   for n in 1 2; do curl -L --fail -C - -O "$B/Qwen4-35B-A3B-UD-Q3_K_XL-0000$n-of-00002.gguf"; done
   ```

2. Prüfsummen kontrollieren. Die Werte stammen von Hugging Face (Stand 09.12.2026). Die Datei `SHA256SUMS` bleibt
   bewusst außerhalb des Teile-Ordners, damit darin nur die beiden `.gguf` liegen.

   ```sh
   cat > ~/qwen4-import/SHA256SUMS <<'EOF'
   8f74f0d5a9dda914c5dc2046249002d529cdbb84155559514921779d68b61810  Qwen4-35B-A3B-UD-Q3_K_XL-00001-of-00002.gguf
   419b93856e79a6f2338160d98d3b6b75042c57786af92c3010405b7b808dc4b4  Qwen4-35B-A3B-UD-Q3_K_XL-00002-of-00002.gguf
   EOF
   sha256sum -c ~/qwen4-import/SHA256SUMS            # beide Zeilen: OK
   ```

   Für `UD-Q4_K_M` überall `UD-Q3_K_XL` durch `UD-Q4_K_M` ersetzen. Die Prüfsumme von Teil 1 ist dann
   `d37d19099ff3c2eebc58c0bea9e0919fb4a1a4697d61e6081660762489b5f433`. Teil 2 ist bei beiden Varianten dieselbe Datei.

3. Modelfile anlegen. `RENDERER`, `PARSER` und die Parameter entsprechen der offiziellen Bibliotheksversion
   (`qwen4:35b-a3b`). Damit bekommt das Modell dasselbe Chat-, Denk- und Werkzeugformat.

   ```sh
   cat > ~/qwen4-import/Modelfile <<'EOF'
   FROM /import
   RENDERER qwen4
   PARSER qwen4
   PARAMETER temperature 1
   PARAMETER top_k 20
   PARAMETER top_p 0.95
   PARAMETER min_p 0
   EOF
   ```

4. Importieren. Ein Hilfscontainer übergibt beide Teile an das laufende Ollama. Das braucht kein sudo, und die
   Dateien bleiben im Home-Verzeichnis. Dauer: einige Minuten.

   ```sh
   cd ~/qwen4-import
   IMG=$(docker inspect codena-ollama --format '{{.Image}}')   # genau das laufende Ollama, kein erneuter Pull
   docker run --rm --network container:codena-ollama -e OLLAMA_HOST=127.0.0.1:11434 \
     -v "$PWD/UD-Q3_K_XL:/import:ro" -v "$PWD/Modelfile:/Modelfile:ro" \
     "$IMG" create qwen4:35b-a3b-q3 -f /Modelfile                   # endet mit "success"
   docker exec -e OLLAMA_HOST=127.0.0.1:11434 codena-ollama ollama show qwen4:35b-a3b-q3   # Capabilities: tools, thinking
   ```

**Falls der Import scheitert:**

| Meldung | Bedeutung und Abhilfe |
|---|---|
| `invalid split GGUF: … has 1 shards, expected 2` | Ein Teil fehlt oder ist unvollständig. Schritt 2 wiederholen und den fehlerhaften Teil neu laden. |
| `no space left on device` | Platz unter `data/` freimachen. Ein halb importiertes Modell räumt `ollama rm` nicht auf, das übernimmt der nächste Ollama-Start. |
| eine andere Meldung zum Ordner oder zu den Teilen | Teile vorher zu einer Datei zusammenführen, wie unten beschrieben. Das braucht noch einmal rund 31 GB. |

Zusammenführen mit dem Werkzeug aus llama.cpp. Ebenfalls lokal geprüft: Das Modell aus der zusammengeführten Datei
bestand dieselbe Fähigkeitsprüfung.

```sh
cd ~/qwen4-import && mkdir -p merged
docker run --rm -u "$(id -u):$(id -g)" -v "$PWD/UD-Q3_K_XL:/in:ro" -v "$PWD/merged:/out" \
  --entrypoint /app/llama-gguf-split ghcr.io/ggml-org/llama.cpp:full \
  --merge /in/Qwen4-35B-A3B-UD-Q3_K_XL-00001-of-00002.gguf /out/Qwen4-35B-A3B-UD-Q3_K_XL.gguf
sed 's#^FROM .*#FROM /import/Qwen4-35B-A3B-UD-Q3_K_XL.gguf#' Modelfile > Modelfile.merged
IMG=$(docker inspect codena-ollama --format '{{.Image}}')
docker run --rm --network container:codena-ollama -e OLLAMA_HOST=127.0.0.1:11434 \
  -v "$PWD/merged:/import:ro" -v "$PWD/Modelfile.merged:/Modelfile:ro" \
  "$IMG" create qwen4:35b-a3b-q3 -f /Modelfile
```

### 4. In Codena einrichten und prüfen

1. Im Konfigurationsdialog unter **KI-Modellprofile & API-Einstellungen** mit **Profil hinzufügen** ein neues Profil
   anlegen, etwa „Qwen4 35B (Test)“. Alle Angaben wie beim vorhandenen Profil „Qwen3-Coder 30B“ übernehmen
   (API-Protokoll Ollama API, Host `http://ollama:11434`), aber mit zwei Änderungen:
   - **Modellname:** `qwen4:35b-a3b-q3`; bei Weg A `qwen4:35b-a3b`.
   - **LLM-Context-Länge:** `16384`. Ollama reserviert diesen Kontext für jede der drei parallelen Anfragen
     (`OLLAMA_NUM_PARALLEL=3`). Mit 65536 passt Qwen4 nicht in den Grafikspeicher.
2. Auf **Fähigkeiten prüfen** klicken. Werkzeuge, Argumente und Ergebnisnutzung sollten grün sein.
3. Im Chat dieses Profil wählen, eine Frage stellen und danach prüfen:

   ```sh
   docker exec -e OLLAMA_HOST=127.0.0.1:11434 codena-ollama ollama ps   # PROCESSOR 100% GPU, CONTEXT 16384
   nvidia-smi                                                           # Restspeicher je Karte
   ```

   - **Ein CPU-Anteil erscheint:** LLM-Context-Länge auf `8192` senken oder bei Q4 auf `UD-Q3_K_XL` wechseln.
   - **Noch Luft frei:** Die Länge kann schrittweise steigen.
4. Das Profil nicht zum Standard machen. Der Pilot bleibt auf Qwen3-Coder, bis der Vergleich entschieden ist.

**Schlägt die Fähigkeitsprüfung bei den Werkzeugen fehl,** das Modell ohne `RENDERER` und `PARSER` neu anlegen.
Ollama nimmt dann die Chat-Vorlage aus der GGUF-Datei:

```sh
docker exec -e OLLAMA_HOST=127.0.0.1:11434 codena-ollama ollama rm qwen4:35b-a3b-q3
sed -i '/^RENDERER\|^PARSER/d' ~/qwen4-import/Modelfile    # danach Schritt 4 von Weg B wiederholen
```

### 5. Aufräumen und Rückweg

- **Nach erfolgreichem Import:** `rm -rf ~/qwen4-import`. Die Dateien gehören dem eigenen Nutzer, das Modell liegt
  dann in `data/ollama`.
- **Qwen4 wieder entfernen:** Das Profil in Codena löschen und
  `docker exec -e OLLAMA_HOST=127.0.0.1:11434 codena-ollama ollama rm qwen4:35b-a3b-q3` ausführen.
- **Zurück auf Ollama 0.30.7:** Qwen4 ist danach nicht mehr nutzbar, die übrigen Modelle laufen weiter. Mit
  `git checkout HEAD -- docker-compose.yml` und erneutem `up -d --no-build ollama` geht es wieder auf 0.40.21.

  ```sh
  cd ~/doctus
  git checkout 1bb645e -- docker-compose.yml
  docker compose up -d --no-build ollama
  ```

## Umstieg von Doctus (bestehende Installation, einmalig)

Datenbank, Modelle, Repositories, `.env`-Schlüssel und alle Einstellungen bleiben erhalten: KI- und Embedding-Profile,
Wissensquellen samt Zugangsdaten, Nutzer, Teams, Projekte, Links und Erkenntnisse. Bereits ausgegebene MCP- und
CI-Tokens gelten weiter. Ausfallzeit: wenige Minuten.

```sh
cd ~/doctus                                          # bisheriger Installationsordner, dort liegen .env und data/
cp .env /sicherer/ort/doctus.env.vor-codena          # zusätzliche Sicherung außerhalb des Ordners
git pull                                             # neuer Stand dieses Repositorys

docker login ghcr.io -u maxdedecke                  # Passwort: Lese-Token
./pull-images.sh
docker logout ghcr.io

./migrate-to-codena.sh
```

Das Skript sichert die `.env` (`.env.vor-codena-<Zeit>`), benennt `DOCTUS_*` in `CODENA_*` um, entfernt die
Container des alten Compose-Projekts `doctus` und startet Codena mit denselben Daten. Der Datenbankname bleibt
`doctus`; das ist so gewollt. Eigene Zusatzdateien wie `docker-compose.proxy.yml` bleiben unverändert; nennt eine
davon noch `doctus`, zeigt das Skript die Stelle an (Dienstnamen wie `ollama` oder `backend-api` sind gleich
geblieben, nur Container heißen jetzt `codena-*`).

Danach meldet sich jede Person einmal neu an. Wer die VS-Code-Erweiterung nutzt, installiert die neue
Codena-Erweiterung und trägt das persönliche Token einmal neu ein. Der Ordner `~/doctus` darf so heißen bleiben.

Zurück auf den alten Stand: `docker compose down`, die gesicherte `.env` zurückkopieren,
`git checkout fcca506` (letzter Doctus-Stand dieses Repositorys), `docker compose up -d --no-build`.

## Voraussetzungen (Neuinstallation)

- Ubuntu 24.04 (oder vergleichbar), Docker mit Compose v2, `git`, `openssl`.
- NVIDIA-Treiber und NVIDIA Container Toolkit: `docker info | grep -i nvidia` muss die Runtime zeigen.
- Internet zu `ghcr.io`, Docker Hub (PostgreSQL, Valkey, Ollama per Digest) und `ollama.com` (Modelle, ~20 GB).
- Lese-Token (classic, `read:packages`; `repo`, falls dieses Repository damit geklont wird).
- Betrieb als normaler Nutzer (z. B. `codenaops`) ohne sudo: Ein Administrator nimmt ihn einmalig in die Gruppe
  `docker` auf (`usermod -aG docker codenaops`, danach neu anmelden); `docker ps` muss dann ohne sudo gehen.
  Die Gruppe `docker` ist gleichwertig zu root auf dem Host. Git, Docker und NVIDIA-Toolkit muss der
  Administrator vorab installieren.

## Ablauf (Neuinstallation)

```sh
git clone https://github.com/maxdedecke/doctus-deploy-1.git ~/codena && cd ~/codena

docker login ghcr.io -u maxdedecke                  # Passwort: Lese-Token
./pull-images.sh
docker logout ghcr.io

./setup-env.sh <server-adresse>                      # genau einmal; legt .env an
cp .env /sicherer/ort/codena.env                     # sofort sichern: ohne MASTER_ENCRYPTION_KEY ist alles unlesbar

docker compose up -d --no-build
docker exec -e OLLAMA_HOST=127.0.0.1:11434 codena-ollama ollama pull hf.co/gpustack/bge-m3-GGUF:Q4_K_M
docker exec -e OLLAMA_HOST=127.0.0.1:11434 codena-ollama ollama cp hf.co/gpustack/bge-m3-GGUF:Q4_K_M bge-m3
docker exec -e OLLAMA_HOST=127.0.0.1:11434 codena-ollama ollama pull hf.co/lmstudio-community/Qwen3-Coder-30B-A3B-Instruct-GGUF:Q4_K_M   # ~19 GB
docker exec -e OLLAMA_HOST=127.0.0.1:11434 codena-ollama ollama cp hf.co/lmstudio-community/Qwen3-Coder-30B-A3B-Instruct-GGUF:Q4_K_M qwen3-coder:30b
docker compose logs backend-api | grep -A3 "Erster Start" # Admin-Passwort, wird nur einmal angezeigt
docker compose ps
curl -sS --noproxy '*' http://localhost:8000/health; curl -sS --noproxy '*' http://localhost:8000/version
```

Danach als Admin anmelden und auf der Sperrseite die Lizenzdatei (`.lic`) hochladen; ohne sie bleibt Codena
gesperrt (siehe „Update einer Codena-Installation“).

`-e OLLAMA_HOST=127.0.0.1:11434` ist hinter einem Firmenproxy nötig: Das Ollama-Image setzt `OLLAMA_HOST=0.0.0.0`,
und diese Adresse nimmt Go nicht vom Proxy aus – ohne den Zusatz geht die CLI über den Proxy und meldet nur
„something went wrong“. Aus demselben Grund `curl --noproxy '*'` für `localhost`. `/health` darf `degraded` zeigen,
wenn allein der LLM-Eintrag fehlschlägt (manche Firmen-LLMs liefern keine Modellliste); entscheidend ist der Chat.

`--no-build` ist Pflicht: Die Compose-Datei enthält Build-Abschnitte für Verzeichnisse, die es hier nicht gibt.

Die Container laufen intern als root; was sie unter `data/` und `repos/` anlegen, gehört daher root. Ohne sudo
löscht man es über einen Container, z. B. `docker run --rm -v "$PWD/data:/d" alpine rm -rf /d/logs`.

## Prüfen

- `docker exec -e OLLAMA_HOST=127.0.0.1:11434 codena-ollama ollama ps` nach der ersten Chatfrage: `PROCESSOR` muss „100% GPU“ zeigen, `CONTEXT`
  65536. Steht dort ein CPU-Anteil, ist das Modell nicht ganz in den Grafikspeicher gekommen.
- `nvidia-smi`: beide Karten (24 GB und 16 GB) belegt, zusammen rund 31 GB bei drei gleichzeitigen Anfragen.
- In Codena unter Einstellungen > KI das Profil „Qwen3-Coder 30B“ öffnen: LLM-Context-Länge 65536; dann
  „Fähigkeiten prüfen“ (Werkzeuge, Argumente, Ergebnisnutzung sollten grün sein).

Läuft der Chat zu langsam oder fehlt Speicher, in `.env` `OLLAMA_NUM_PARALLEL` und `INFERENCE_MAX_CONCURRENCY`
gemeinsam senken (z. B. auf 2) und `docker compose up -d --no-build` erneut ausführen.

## Danach

- Ports 3000 und 8000 sind ohne TLS auf allen Schnittstellen offen: Firewall und Reverse Proxy davor, bevor echte
  Daten hineinkommen (`docs/DEPLOYMENT.md`, Abschnitt TLS im Codena-Repository).
- Pakete in GitHub (Profil > Packages), dieses Repository und beide Tokens nach dem Rollout löschen; die Images
  enthalten den Anwendungscode.
