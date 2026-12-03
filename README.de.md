# SASD Repository Inspector

[English](README.md)

Zentrale Zustandsübersicht über mehrere lokale Git-Arbeitsverzeichnisse. Das Werkzeug soll rekursiv Repositories entdecken, Branch, letzten Commit, lokale Änderungen, Konflikte und die Beziehung zum lokal bekannten Upstream zusammenfassen. Es ergänzt Git, ersetzt es nicht.

**Status:** Projektvorbereitung; noch kein ausführbares Programm. Zielversion 0.1.0.

Geplante Aufrufe:

```sh
python3 -m sri scan ~/Development
python3 -m sri scan ~/Development /srv/git --format json
python3 -m sri --help
python3 -m sri --version
python3 -m unittest discover -s tests -v
```

Vorgesehen: Debian 12, Python ab 3.11, Git ab 2.39, keine zusätzlichen Python-Pakete. Nur vertrauenswürdige lokale Repositories ohne erhöhte Rechte untersuchen. Keine Netzwerkzugriffe oder beabsichtigten Änderungen an untersuchten Repositories. Der lokal bekannte Remote-Stand kann veraltet sein. Unvollständige Scans werden nicht als Erfolg ausgegeben.

[Entwicklungsvertrag](DEVELOPMENT-CONTRACT.md), [Anforderungen](REQUIREMENTS.md), [Schnittstelle](docs/CLI.md), [Git-Semantik](docs/GIT-SEMANTICS.md), [Roadmap](ROADMAP.md). Englische Spezifikationen sind maßgeblich; die deutsche Einführung ist informativ. [MIT-Lizenz](LICENSE).
