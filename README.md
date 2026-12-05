# Godot-4.7.2-Exportvorlage für macOS (verschlüsselte PCK)

Kleines Hilfs-Repo: Es baut auf einem GitHub-Actions-macOS-Runner die macOS-Exportvorlage
(universal, arm64 + x86_64, `template_release`) aus der offiziellen Godot-4.7.2-Quelle, mit
eingebautem PCK-Schlüssel.

- `.github/workflows/mac-vorlage.yml`: Workflow, nur manueller Start (`workflow_dispatch`).
- `wop-schluessel.patch`: legt den Schlüssel in der Vorlage nur maskiert ab und setzt ihn beim
  Programmstart zusammen. Der Patch enthält keinen Schlüssel.

Die Quelle wird von der offiziellen Release-Adresse geladen und gegen eine fest eingetragene
SHA-512 geprüft. Der Schlüssel kommt nur aus einem Repository-Secret. Die fertige Vorlage wird
vor dem Hochladen verschlüsselt; als Artefakt erscheint nur `macos.zip.enc` (1 Tag aufbewahrt).
