# Animazione corpo kart — rollio e beccheggio cartoon

File toccati: `Assets/00.Project/02.Gameplay/02.Script/CarController1sos.cs`,
`Assets/00.Project/02.Gameplay/Editor/KartControllerEditor.cs`.
Scena intatta, nessun asset nuovo, nessun campo serializzato rinominato.

## Contesto

Il corpo del kart (la `grafica`, con dentro il mesh e il personaggio) seguiva solo
l'allineamento al terreno e lo yaw visivo del drift. In curva restava piatto,
in accelerazione/frenata non reagiva, boost e atterraggi non si sentivano.
Il personaggio (arti, bob, flip) resta fuori da questa modifica.

## Soluzione

Nuovo blocco "Corpo kart (animazione visiva)" in `KartController`:

- due molle smorzate (semi-implicite, `AggiornaMolla`) per **rollio** (Z) e
  **beccheggio** (X), applicate in coda alla rotazione del visual dentro
  `LateUpdate`, dopo `UpdateGroundAlignmentVisual`;
- bersagli calcolati dal `Rigidbody`:
  - rollio = **velocita' di rotazione (yaw) x velocita' attuale**: il corpo si
    piega verso l'interno della curva, di piu' man mano che il kart va veloce
    (a kart fermo resta dritto). Non usa l'accelerazione laterale della
    velocity perche' questo controller ricostruisce la velocity nel frame del
    muso e quell'accelerazione risulta ~0;
  - beccheggio = accelerazione longitudinale (muso su accelerando, giu'
    frenando) + boost (`PesoCorsaFase`) + volo (il muso segue la traiettoria);
- colpo di beccheggio all'atterraggio, scalato dalla velocita' verticale di
  caduta accumulata in aria;
- tremolio del boost sommato fuori dalla molla (non viene inseguito);
- `AzzeraAnimazioneCorpo()` su teleport/respawn e spegnimento controlli, per
  evitare colpi fittizi da velocity azzerata.

La rotazione e' solo visiva: la fisica, `visualYawDegrees` e la direzione del
muso non cambiano. Gli angoli sono limitati (rollio max 2x il massimo,
beccheggio ±30°) come rete di sicurezza.

## Parametri di default (Inspector, gruppo "Corpo kart (animazione)")

| Campo | Default | Nota |
|---|---|---|
| `animaCorpoKart` | true | interruttore globale |
| `corpoRollioMassimo` | 12° | negativo = piega verso l'esterno |
| `corpoRollioVelocitaRiferimento` | 6 m/s | a questa velocita' la piega e' piena |
| `corpoRollioSterzataRiferimento` | 180 °/s | saturazione della sterzata |
| `corpoRollioFrequenza` | 2.4 Hz | reattivita' |
| `corpoRollioSmorzamento` | 0.42 | sotto 1 = rimbalzo cartoon |
| `corpoBeccheggioMassimo` | 6° | accel/frenata |
| `corpoBeccheggioRiferimento` | 10 m/s² | saturazione |
| `corpoBeccheggioFrequenza` | 2.8 Hz | reattivita' |
| `corpoBeccheggioSmorzamento` | 0.45 | sotto 1 = rimbalzo |
| `corpoBeccheggioBoost` | 3.5° | muso in su col boost |
| `corpoBeccheggioAriaMassimo` | 7° | salita/caduta |
| `corpoRiferimentoVelocitaAria` | 8 m/s | saturazione in volo |
| `corpoImpulsoAtterraggio` | 220 °/s | colpo al contatto |
| `corpoRiferimentoAtterraggio` | 7 m/s | caduta = impatto pieno |
| `corpoTremolioBoost` | 1.2° | 0 = spento |
| `corpoTremolioBoostFrequenza` | 17 Hz | vibrazione |

## Verifica

- Compile batch Unity 6000.0.70f1: nessuna riga `error CS`.
- Playtest: in curva il corpo si piega e si assesta con un rimbalzo; in
  accelerazione il muso sale, in frenata scende; col boost muso su + tremolio;
  in salto il muso segue la traiettoria; all'atterraggio colpo verso il basso e
  ritorno. Nessun effetto su traiettoria, collisioni o drift.
- Nota: ruotando tutto il visual attorno all'origine, alle pieghe massime le
  ruote possono affondare leggermente nel terreno. Se disturba, abbassare
  `corpoRollioMassimo` o `corpoBeccheggioMassimo`.

## Possibili passi successivi (fuori scope)

- Scrollo laterale/verticale del solo mesh (squash & stretch) con riferimento
  dedicato al `Base_modello_kart`.
- Scrollo sugli urti (`OnCollisionEnter`) oltre agli atterraggi.
- Rifinitura del personaggio (gambe/braccia/bob/flip) in un secondo branch.
