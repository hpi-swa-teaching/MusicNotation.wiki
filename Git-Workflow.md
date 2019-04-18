# Git Workflow
Wir verwalten unser Git-Repo außerhalb von Squeak mit unseren gewohnten Git-Tools (z.B. auch mit SSH-Keys etc.).
Und nutzen den Git-Browser in Squeak um durch das Repo zu navigieren, Commits in das Image zu laden und Änderungen als Commit zu speichern.
Alle weiteren Git Aktionen erledigen wir außerhalb. Also insbesondere pullen und pushen von Änderungen.

## Pullen
Zunächst müssen alle aktuellen Änderungen geladen werden:
```
git pull
```

## Branches
Um auf einer remote Branch zu arbeiten müssen wir diese erst lokal auschecken (außerhalb):
```
git checkout <branch-name>
```

Danach können wir auf diese Branch im Git-Browser (in Squeak) wechseln und die Objekte auschecken.

## Commiten und pushen
Wenn man entsprechend Änderungen in seinem Image gemacht hat kann man diese im Git-Browser commiten. Und ggf. außerhalb pushen:
```
git push
```

---

> TODO: Bei Problemen oder besseren Alternativen bitte anpassen!