# Allgemeine Regelungen
* Die Kommunikation und Dokumentation im Repository erfolgt in der Regel auf Deutsch. Ausnahmen hierfür sind:
  * Issues
  * Commit-Messages
  * Branch-Namen     
   
  Diese sind auf Englisch zu verfassen.

* Der Android-Code wird in Kotlin geschrieben. Die Einhaltung von allgemeinen [Kotlin Coding Conventions](https://kotlinlang.org/docs/reference/coding-conventions.html) sowie des [Kotlin Style Guides für Android](https://developer.android.com/kotlin/style-guide) wird mithilfe von [Detekt](https://github.com/detekt/detekt) und [Ktlint](https://github.com/JLLeitschuh/ktlint-gradle) überprüft (sowohl lokal als auch im Repository).
* Sobald man mit der Bearbeitung eines neuen Issues beginnt, weist man sich im Issue-Tracker dem entsprechenden Issue zu, damit klar ersichtlich ist, wer gerade woran arbeitet.

# Commit Messages
Alle Commit Messages sollten die folgenden Richtlinien für gute Commit-Messages einhalten:
  - Die Kopfzeile/Commit-Titel sollte in der Regel nicht viel länger als 50 Zeichen sein
  - Der Titel wird im Imperativ formuliert (d.h. "Fix" statt "Fixed" oder "Fixes")
  - saubere Trennung von Titel und Body einer Commit - Nachricht (falls vorhanden) durch eine Leerzeile
  - Commit-Titel beginnen mit einem Großbuchstaben 
  - Am Ende des Commit-Titels ist kein Punkt
  - Im Commit-Body (falls überhaupt sinnvoll/nötig) steht was und warum etwas getan wurde (NICHT wie!)   
   
  Diese basieren auf den [7 Guidelines von Chris Beams](https://chris.beams.io/posts/git-commit/).   
    
**Beispiel:**   
Fix user position bug during route creation

Now routes also show the current user position at the beginning, which improves ...


# Branching - Strategie
- Auf dem Master-Branch befindet sich immer eine vollständig getestete und funktionsfähige Version der Anwendung. Ein Push auf den Master wird zusätzlich in Form eines neuen Releases im Repository dokumentiert.
- Um versehentliches Mergen in den Master zu verhindern, wurde der Develop-Branch als Default-Branch eingestellt.
- Das Repository ist in Master- und Develop-Branch sowie Feature-Branches aufgeteilt. Jedes Issue wird von einem Projektmitglied in einem separaten Feature-Branch bearbeitet und nach Fertigstellung der Arbeit und über einen Pull Request in den Develop-Branch zurückgemerged.
- Benennung der Feature-Branches erfolgt im _Kebab-Case_:     
#IssueNumber-name-of-feature, z.B. #2-Integrate-And-Setup-Firebase

# Review - Strategie
* Bei jedem Pull Request wird ein (geeignetes) Teammitglied als Reviewer zugewiesen, der den Code auf Einhaltung der allgemeinen Guidelines sowie auf logische Fehler nochmal überprüft.
* Reviews für einen Pull Request sollten (sofern möglich) spätestens 48h nach Stellen des Request abgeschlossen werden, um eine zügige Arbeitsweise zu ermöglichen. Sollte das nicht möglich sein, wird kurzfristig eine anderes Teammitglied als Reviewer zugeteilt.
* Beim Review wird neben individuellen Kommentaren zu bestimmten Code-Abschnitten (falls erforderlich) immer eine Checkliste (liegt als Text-Template vor) mit allgemeinen Guidelines überprüft und ausgefüllt im Kommentar für das Review eingefügt.
* Kleine Änderungen und Anpassungen dürfen auch vom Reviewer durchgeführt werden, erfordern aber eine weitere Kontrolle durch den Ersteller des Pull Requests.
* Auch der Reviewer darf den Pull Request mergen, wenn kein Änderungs-/Diskussionsbedarf nötig, um die Arbeit zu beschleunigen.

# APK Release
* Checkout `master`
* Merge `develop` into `master` locally.
* Create git tag with new version
* Push master to origin

Full workflow:
```
git checkout master
git merge develop
git tag -a 1.0.0 -m "version 1"
git push origin master --tags
```