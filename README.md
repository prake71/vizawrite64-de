# VIZAWRITE 64 – Deutsche Übersetzung

Arbeitsfassung 0.9.3: Kapitel 1–10, Anhänge, Erweiterungen und historische Rechtshinweise. Inhaltlicher Detailabgleich noch offen. Die Vorlage ist die dänische Ausgabe von ANSAR Software.

## Linux Mint

    sudo apt install latexmk texlive-luatex texlive-lang-german texlive-latex-extra texlive-fonts-recommended
    make

Ergebnis: `main.pdf`. Mit `make clean` werden Build-Dateien entfernt.

`main.tex` steuert die Kapitel, `commodore.sty` das Layout. Kapitel liegen in `chapters/`. In Emacs kann AUCTeX mit LuaLaTeX verwendet werden.

Bis zum Ersatz durch eigene Screenshots bleiben die Originalabbildungen unverändert in `images/original/` ablegen; nur zuschneiden, nicht nachzeichnen. Einbindung: `\originalbild{datei.png}{Deutsche Bildunterschrift}{Originalseitenzahl}`. Eigene Screenshots liegen unverändert in `images/` und werden mit `\screenshot{datei.png}{Bildunterschrift}` eingebunden. Kapitel 1 enthält keine Abbildungen. Tastaturbefehle mit `\taste{F1}`, Befehle mit `\befehl{LOAD}` setzen. Keine Schriftdateien werden mitgeliefert.

Die Übersetzung ist eine private Arbeitsfassung; Rechte am Original bleiben unberührt.
