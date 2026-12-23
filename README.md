# VIZAWRITE 64 – Deutsche Übersetzung

**Version 1.0:** Deutsche Bearbeitung des VIZAWRITE-64-Handbuchs
mit den Kapiteln 1–10, Anhängen, Erweiterungen und historischen
Rechtshinweisen. Grundlage ist die dänische Ausgabe von ANSAR Software.

## Linux Mint

    sudo apt install latexmk texlive-luatex texlive-lang-german texlive-latex-extra texlive-fonts-recommended
    make

Ergebnis: `main.pdf`. Mit `make clean` werden Build-Dateien entfernt.

`main.tex` steuert die Kapitel, `commodore.sty` das Layout. Kapitel liegen in `chapters/`. In Emacs kann AUCTeX mit LuaLaTeX verwendet werden.

Historische Originalabbildungen liegen in `images/original/`; sie werden nicht nachgezeichnet. Einbindung: `\originalbild{datei.png}{Deutsche Bildunterschrift}{Originalseitenzahl}`. Eigene Screenshots liegen unverändert in `images/` und werden mit `\screenshot{datei.png}{Bildunterschrift}` eingebunden. Kapitel 1 enthält keine Abbildungen. Tastaturbefehle mit `\taste{F1}`, Befehle mit `\befehl{LOAD}` setzen. Keine Schriftdateien werden mitgeliefert.

Die Übersetzung ist eine private, inoffizielle deutsche Ausgabe;
Rechte am Original bleiben unberührt.

