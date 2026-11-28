# Git-logg

Klistra in utskrifter och svara på frågorna. Det här är din dokumentation av dagens arbete.

## 1. Utgångsläget

Skriv ut `git log --oneline --graph --all` direkt efter att du klonat. Klistra in här:

```
`git log --oneline --graph --all`
* 5a5841d (HEAD -> main, origin/main, origin/HEAD) Modul 5 i TypeScript med Vite
* 3804533 Add files via upload
* f7a13a4 Add files via upload
* c9a0075 Initial commit

`git branch -a`
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/main

`git status`
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

## 2. Merge utan konflikt

Klistra in `git log --oneline --graph --all` efter merge:

```
*   5ffb7e4 (HEAD -> main, origin/main, origin/HEAD) Merge branch 'meny-nyheter'
|\
| * 59ca1e2 (meny-nyheter) Lägg till kanelbulle på menyn
* | 4bdbdb0 Lägg till telefonnummer
|/
* d24c40c Gjorde steg 1. Klistrade in loggen i git-logg.md
* 5a5841d Modul 5 i TypeScript med Vite
* 3804533 Add files via upload
* f7a13a4 Add files via upload
* c9a0075 Initial commit
```

Fråga: Vad är skillnaden mellan en _fast-forward_-merge och en merge som skapar en egen merge-commit? Svara med egna ord:

En fast-forward-merge kombinerar inte två separata grenar, medan en merge-commit skapas när två grenar har utvecklats parallellt och när Git slår ihop dom.

## 3. Konflikten

Klistra in filen med konfliktmarkörerna, precis som den såg ut innan du löste den:

```
Vardagar: 07–18
<<<<<<< HEAD
Helger: 10–17
=======
Helger: 09–18
>>>>>>> oppettider-sommar
Röda dagar: stängt

```

Fråga: Vad betyder `<<<<<<< HEAD`, `=======` och `>>>>>>> grennamn`?

`<<<<<<< HEAD` betyder början på den aktuella versionen i den gren som jag står på.

`=======` är en avgränsare som skiljer de två versionerna åt.

`>>>>>>> grennamn` betyder slutet på den andra versionen (den inkommande versionen som orsakar konflikten).

Hur löste du den, och varför blev det så?

Jag valde att Acceptera inkommande ändring, eftersom vi får anta att sommaren precis har börjat och att det är öppettiderna för sommaren som gäller.

## 4. Ångra

Vad är skillnaden mellan `git restore`, `git revert` och `git reset`? Vilken är säkrast när ändringen redan är pushad?

git restore raderar ändringar som inte är committade.
git revert skapar en ny commit som upphäver den tidigare committen. Historiken bevaras.
git reset flyttar grenen bakåt till den tidigare committen och raderar ändringarna som är gjorda i den nuvarande.

git revert är säkrast eftersom det skapar en ny commit som ångrar en tidigare commit utan att skriva om historiken. Jag skulle alltså kunna ångra att jag gjorde en git revert, och få tillbaka de tidigare ändringarna om jag vill.

## 5. Pull request

Länk till din pull request (på ditt eget repo):

https://github.com/theronsan/ronnie-m5-dag09-git-grenar/pull/1

## 6. Reflektion

Vad är det värsta som kan hända om man kör `git push --force` på en gren som andra använder?

Det som händer är att jag skriver över den gemensamma historiken med min egna lokala historik. De commits som andra har gjort kommer inte längre att synas i historiken. Arbete kan gå förlorat, och det kan skapa konflikt när andra team-medlemmar sedan ska pusha sina ändringar.

## Kommentar för Steg 8 i README.md (Varför man aldrig ska committa en .env-fil):

En .env-fil innehåller lösenord och API-nycklar. Eftersom man inte vill dela sina lösenord och nycklar med hela internet ska man aldrig committa en .env-fil.
