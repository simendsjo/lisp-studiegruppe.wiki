# Doom Emacs

[Doom Emacs](https://github.com/doomemacs/) er en populær Emacs distribusjon.

Installer emacs via package manager. Helst 28.1.

```
$ git clone --depth 1 https://github.com/doomemacs/doomemacs ~/.emacs.d
$ ~/.emacs.d/bin/doom install
```

Fjern kommentaren fra linjen common-lisp i `~/.doom.d/init.el`.
- `~/.emacs.d/bin/doom sync` for å installere pakkene
- `~/.emacs.d/bin/doom doctor` for å se etter problemer som manglende tredjeparts verktøy

Så kan vi teste det:
Start `emacs`.
- `Space` åpner kontekstmenyer
- `C-h` åpner hjelp
- `C-g` er avbryt
- `C-c` viser meny med en del
- Alt tasten kalles Meta.
- `M-x` lar deg søke og kjøre kommandoer

Åpne en fil som ender med `.lisp`. Repl skal starte automatisk i bakgrunnen.
- `C-c` viser en del mulige kommandoer
- `C-z` bytter til repl vinduet

Finnes sikkert en del plugins til vscode o.l. som fungerer bra også, men jeg
mistenker at opplevelsen kan være bedre for akkurat utvikling av Lisp enn så
lenge.



