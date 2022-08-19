# Lisp studiegruppe

## Få hjelp!
- [Lisp serveren på Discord](https://discord.gg/Ge4mnqm8C6)
- [#lisp i Bekk-Slacken](https://bekk.slack.com/archives/CF9DXMSSG)

## Dialekter
Hvilken dialekt man ønsker å se nærmere på kommer veldig an på hva man ønsker å teste ut.

- [[Common Lisp]] er gammelt, standardisert, stabilt, stort, komplett, dokumentert, har mange implementasjoner og generelt sett språket man kaller Lisp i dag.
- [[Clojure]] er moderne, fokus på data-orientert og funksjonell programmering på JVM.
- [[Scheme]] er lite (bortsett fra r6rs og kommende r7rs-large), fokus på funksjonell programmering, ment å være elegant og lett å lære. Har mange implementasjoner.
- [[Racket]] (tidligere PLT Scheme) har utgangspunkt i Scheme. Fokus på å enkelt lage programmeringsspråk og (E)DSL-er.

Se [Lisp Family Programming Languages](https://en.wikipedia.org/wiki/List_of_Lisp-family_programming_languages) for en liste over språk i familien.

## Workshops
- [[Workshops]]

## Den initielle "bli med på studiegruppe" meldingen
Hva er det som gjør at Lisp fremdeles er i bruk etter snart 70 år? Og i motsetning til Fortran er det mange som liker det? Nye dialekter popper opp med jevne mellomrom, og du har kanskje hørt om Clojure og Rich Hickey? Og kanskje du har leser Hacker News (https://news.ycombinator.com), som er skrevet i en Lisp som heter Arc laget i en Lisp som heter Racket av Paul Graham?

Rust er blant verdens mest elskede språk, men først i 1.46.0 ble if let introdusert. I Lisp kan slike ting lages som et bibliotek. F# fikk nylig string interpolation, noe som også lages som bibliotek i Lisp. Så mens brukere av andre språk pent må vente på endringer i selve språket kan brukere av Lisp selv utvide språket! I Lisp er kode representert som data, noe som gjør det lett å skrive kode som skriver kode. I Lisp utvider man gjerne språket til å best kunne beskrive domenet slik at domenelogikken blir klar, tydelig og vedlikeholdbar. Dette er (E)DSL utvikling på et helt annet plan enn hva er mulig i andre språk. I Lisp er objektorientering laget som et bibliotek.

Common Lisp er språket man snakker om når man sier "Lisp" i dag. Det var en konsolidering av flere Lisp dialekter som hadde blitt utviklet tiårene før, og ble spesifisert i 1984. I 1994 fikk det en ANSI standard, og språket i seg selv er kraftig nok til at man fortsetter å utvide det via bibliotek uten å måtte endre standarden!

I dag er det mange språk som har en REPL, men disse er bare en skygge av hva som er mulig i f.eks. Common Lisp. Man kan utvide hele programmer via REPL, og redefinere hele programmer inklusive klasser og oppdatere data på eksisterende instanser mens de kjører. Sammen med at stacken ikke poppes ved feil, kan man interaktivt utvikle programmer selv under feilsituasjoner, noe som er helt unikt og gjør at man har roundtrip tid på sekunder og aldri må vente på bygging e.l.

Som sagt er Lisp en familie av språk, og man har en Lisp for det meste:
- Common Lisp: Pragmatisk, produksjonsklart, standardisert
- Scheme: Lite og elegant for læring og produksjon. Mange underdialekter.
- Clojure: Moderne, funksjonelt, data-orientert (finnes også en dotnet port)
- ClojureScript: Clojure som kompilerer til JavaScript
- uLisp: For mikrokontrollere
- Racket: Bygget videre fra Scheme. For å utvikle programmeringsspråk (og DSL-er)
- Fennel: Kompilerer til Lua
- Hy: Kompilerer til Python
- LFE: Kompilerer til Erlang
- .. og mange andre .. https://en.wikipedia.org/wiki/List_of_Lisp-family_programming_languages

De forskjellige dialektene har forskjellig fokus og økosystemer som gjør dem egnet til forskjellige ting.
Det finnes også applikasjoner som har god utnytte av Lisp:
- Emacs: Laget i Emacs Lisp, og man kan utvide editoren på måter som er umulig i andre editorer. Kalles ofte mer et operativsystem enn en editor.
- Guix: Et purely functional operativsystem i likhet med Nix laget i GNU Guile Scheme
- AutoCAD: Benytter AutoLISP for utvidelse

Å lære seg Lisp er noe som gjør deg til en bedre utvikler, så selv om du ikke kommer til å bruke det i produksjon er det vel verdt å finne ut hvordan språket fremdeles holder seg til tross for pensjonsalder. Og så er det veldig moro å utvikle i språk som ikke legger mange restriksjoner på deg.

Kanskje du synes det virker interessant å se litt på Lisp? Join #lisp, så kan vi lære sammen. Selv har jeg fokus på Common Lisp og benytter Emacs, og tenker legge ut litt ressurser og tips til hvordan å komme i gang. Om man vil lage frontend, kanskje ClojureScript er interessant? Man kan bruke Fennel og Löve2D for å lage spill som kan kjøres i nettleseren. Kanskje du vil sette opp et deterministisk OS med Guile og Guix. Mulighetene er mange, så join kanalen, finn noe du vil teste ut, og spør i vei. Det er også en Lisp Discord som er aktiv der det er lett å spille ball og få hjelp: https://discord.gg/Ge4mnqm8C6
