# Penbound für Windows

[Website](https://penbound.pages.dev) · [Veröffentlichte Versionen](https://github.com/penbound/penbound-releases/releases)

Dieses Repository verteilt Windows-Versionen von Penbound. Quellcode, persönliche Notizen und Zugangsdaten gehören nicht hierher.

## Downloads

Die Website verweist über /downloads/windows auf die freigegebene EXE in GitHub Releases. Der Installer gehört nicht ins Cloudflare-Paket. Wenn noch keine Version freigegeben ist, bleibt der Download deaktiviert.

## Release prüfen

1. Version im Format vX.Y.Z als Entwurf anlegen. Installer, zugehörige .blockmap und .sha256 hochladen.
2. Unter Actions den Workflow „Windows release check“ für den Tag starten. Der Entwurfsmodus prüft Dateigrössen und Prüfsumme. Für Produktionsprüfungen die Repositoryvariable WINDOWS_PUBLISHER auf den zertifizierten Herausgeber setzen und den Produktionsmodus aktivieren. Dafür zusätzlich die vom signierten Build erzeugte latest.yml hochladen.
3. Erst nach bestandener Produktionsprüfung und einem Installationstest veröffentlichen. Die Prüfung veröffentlicht selbst nichts.
4. Das im Websiteprojekt geprüfte Cloudflare-Paket mit /windows-updates/latest.yml und den Weiterleitungen bereitstellen. Frühere Release-Dateien für laufende Updates verfügbar lassen.

Eine Prüfsumme allein bestätigt keine Herausgeberidentität. Verwende für öffentliche Installationen nur die vertrauenswürdig signierte Version.
