# Common Lisp

Common Lisp er konsolideringen av mange forskjellige Lisp-dialekter (men primært
Maclisp) som hadde divergert over tiårene før. For å faktisk få brukere til å
konvertere over var det viktig å være så tilbakekompatibel som mulig, og det er
dermed ikke den vakreste Lisp dialekten. Den ble begynt standardisert i 1981,
fikk første dokumentasjon publisert i 1984, andre utgave av denne i 1990, og en
ANSI standard i 1994. Den er stabil og har mange implementasjoner.

## Implementasjoner

Av de mange implementasjonene er [Steel Bank Common Lisp (SBCL)](http://www.sbcl.org/)
og [Clozure Common Lisp (CCL)](https://ccl.clozure.com/) de mest populære for
vanlig bruk på desktop.  Begge disse burde være lett tilgjengelig i
operativsystemets pakkesystem.

## Quicklisp (pakkehåndtering)

I tillegg til en kompilator trenger man pakkehåndteringssystemet
[Quicklisp](https://www.quicklisp.org) for å lett laste ned kode. Se hjemmesiden
for hvordan man setter det opp, men kort fortalt er det

```
$ curl -O https://beta.quicklisp.org/quicklisp.lisp
$ sbcl --load quicklisp.lisp
```

```
* (quicklisp-quickstart:install)
* (ql:add-to-init-file)
```

Det finnes en del som ikke ligger i Quicklisp repo eller oppdateres raskere, så
man burde legge til [Ultralisp](https://ultralisp.org/) repoet også.

Dette gjøres også fra Lisp REPL
```
* (ql-dist:install-dist "http://dist.ultralisp.org/" :prompt nil)
```

For å laste inn et bibliotek benytter man `(ql:quickload "navnet-på-systemet")`.
Den vil også søke gjennom `~/quicklisp/local-projects`, så man kan f.eks. legge
inn symlinks til egne prosjekter der for å lett åpne dem.

For å starte [clog-builder](https://github.com/rabbibotton/clog):
```
* (ql:quickload "clog/tools")
* (clog-tools:clog-builder)
```

## Editor

Emacs (og distribusjoner som [[Doom Emacs]]) har god støtte for Lisp ut av boksen.

## Ressurser

- [common-lisp.net](https://common-lisp.net/): Common Lisp Foundation drevet side. Liste med nyttige ressurser m.m.
- [Common Lisp: A Gentle Introduction to Symbolic Computation](https://www.cs.cmu.edu/~dst/LispBook/): Introduksjonsbok (gratis). Har mange øvelser.
- [Practical Common Lisp](https://gigamonkeys.com/book/): Introduksjonsbok (gratis)
- [Awesome Common Lisp](https://awesome-cl.com/): A curated list of awesome Common Lisp frameworks, libraries and other shiny stuff.
