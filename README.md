# Windgarten

Ein ruhiges Geschicklichkeitsspiel für Android (Hochformat, läuft im Browser oder als WebView/PWA).

## Idee

Pusteblumen-Samen schweben vom Himmel. **Mit Wischgesten erzeugst du Wind**, der die Samen in Wischrichtung trägt – je näher am Finger, desto stärker.

- Landet ein Samen auf **dunkler Erde**, wächst dort eine Blume (1 Punkt).
- Landet er auf **grauem Stein**, ist er verloren. Nach acht verlorenen Samen endet die Runde.
- Nach jeweils sechs Blumen wandern die fruchtbaren Stellen, und mit der Zeit fallen mehr Samen schneller.

Man berührt die Samen nie direkt, sondern lenkt sie nur mittelbar. Das fühlt sich weich und ein wenig unberechenbar an – und der Garten am unteren Rand füllt sich sichtbar mit Blumen.

## Warum gut fürs Handy

- Wischen als einzige Eingabe, beliebig ungenau – auch für kleine Kinder spielbar
- Kein Zeitdruck am Anfang, steigert sich sanft
- Freundliche Optik, kein Text nötig
- Ein Canvas, keine Abhängigkeiten

## Stand

`index.html` ist ein spielbarer Prototyp. Auf dem Handy im Browser öffnen oder lokal ausliefern:

```
npx serve .
```

## Ausbau-Ideen

- Hindernisse in der Luft (Wolken, Vögel, Spinnennetze)
- Verschiedene Samenarten mit eigenem Flugverhalten (Ahorn-Propeller, schwere Eicheln)
- Dauerhafter Garten, der über Runden hinweg weiterwächst
- Mikrofon-Modus: wirklich ins Handy pusten
- Verpackung als Android-App (Trusted Web Activity oder Capacitor)
