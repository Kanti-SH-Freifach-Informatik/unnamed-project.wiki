## Vorgehen in Git

Da mehrere Personen gleichzeitig an diesem Projekt arbeiten, ist es wichtig, dass wir uns an gewisse Regeln halten, damit wir aneinander vorbeikommen.

### Branches

In Sourcetree sind links in der Übersicht die Branches aufgelistet. Folgende Branches sind wichtig:

- `main`: Das ist der Hauptbranch. Hier werden Änderungen erst aufgespielt, wenn sie bereit für den Release sind.
- `develop`: Dieser Branch spiegelt den aktuellen Entwicklungsstand wieder. Beachte, dass dieser Branch zwar neuere Änderungen als `main` enthält, der Stand auf diesem Branch aber trotzdem immer funktionieren sollte. **Also niemals unfertige Änderungen auf diesen Branch pushen!**
- `feature/*`: Das sind Feature-Branches, und davon kann es beliebig viele geben. Auf ihnen sind vorläufige Änderungen zu einem spezifischen Feature enthalten. Es ist auch erlaubt, unfertigen und ungetesteten Code auf diese Branches zu pushen.

### Workflow

1. Wenn du mit der Arbeit an einem neuen Feature beginnst, öffnest du dafür immer einen Feature-Branch. Gib ihm einen sprechenden Namen, z.B. `feature/game_overview`. Du kannst in Sourcetree einen neuen Branch erstellen, indem du auf den Knopf "Branch" klickst und den Namen deines neuen Branches eingibst. Achte darauf, dass du auf dem `develop`-Branch bist, wenn du deinen neuen Branch erstellst, so bist du immer auf dem neusten Stand. Auf diesem Branch arbeitest du nun, bis du mit deinem Feature fertig bist.
2. Wenn du deine Arbeit abgeschlossen hast, und deine Änderungen auf den `develop`-Branch aufspielen möchtest, musst du deinen Brunch pushen und erstellst dann hier in Github einen sogenannten "Pull Request". Navigiere zum Reiter [Pull Requests](https://github.com/Kanti-SH-Freifach-Informatik/unnamed-project/pulls) und erstelle einen neuen Pull Request, der deinen Feature-Branch in den `develop`-Branch mergt.
3. Dein Pull Request wird nun von einer anderen Person angeschaut und überprüft. Zu Beginn werde das ich sein, später könnt ihr das auch gegenseitig machen. So wird sichergestellt, dass der Code, der auch von anderen Personen verwendet wird, korrekt ist und eine gewisse Qualität hat. Wenn der Code passt, wird er in durch das Schliessen des Pull Requests in den `develop`-Branch gemergt.