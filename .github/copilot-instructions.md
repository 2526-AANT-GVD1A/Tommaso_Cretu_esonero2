# Istruzioni per GitHub Copilot

Progetto: gioco arcade di kart in Unity 6 (URP), progetto d'esame universitario.
Il codice, i commenti e i nomi interni sono in italiano: mantieni la stessa lingua.

## Messaggi di commit

Quando generi un messaggio di commit (pulsante "Generate Commit Message" di VS Code),
segui queste regole senza eccezioni.

**Lingua**
- Scrivi solo in italiano. Nessuna parola in inglese, tranne i nomi propri
  tecnici già usati nel progetto (Unity, URP, KartController, HUD...).

**Lunghezza**
- Una sola riga, massimo ~60 caratteri.
- Niente corpo del messaggio, niente elenchi puntati, niente footer
  (no "Co-authored-by", no riferimenti a tool o AI).

**Stile**
- Minuscolo all'inizio, nessun punto finale, nessuna emoji.
- Tono diretto e pratico, come lo scriverebbe lo studente a mano:
  breve, concreto, a volte un po' informale.
- Verbo all'infinito o sostantivo: "sistemata camera fine livello",
  "aggiunto audio menu", "fix collisione muri".
- Se servono più parole, separale con spazi; usa `_` solo per i casi
  in cui descrivi un blocco di lavoro ("pre_fix_intro", "test_audio_zona").
- Niente prefissi Conventional Commits (`feat:`, `fix:`, `chore:`).
- Descrivi cosa cambia davvero, non "modifiche varie" o "aggiornamenti".

**Esempi buoni**
```
sistemata camera fine livello
aggiunto audio menu
fix collisione muri
menu test sprite anim
tolto salto doppio errato
```

**Esempi da evitare**
```
feat: implemented comprehensive camera system for end-level sequence
Update files
modifiche varie ai file del progetto e correzioni minori
```

## Codice

- Commenti e tooltip in italiano, brevi e concreti.
- Rispetta i nomi file/classe esistenti, anche quando non coincidono
  (es. `CarController1sos.cs` contiene `KartController`): non rinominarli.
- Non cambiare i valori fisici del kart (gravity, interpolation, collision detection)
  né i layer `ground`, `Vehicle`, `Muris`, `Oggeto`.
