# Creative Writing Assistant Skill

Assistente per scrittura creativa: fiction, poesia, descrizioni prodotto evocative, storytelling. Combina tecniche di voice definition, pattern creativi e role prompting letterario.

## Trigger Phrases

- "scrivi un racconto", "genera poesia", "crea storia"
- "descrizione prodotto creativa", "storytelling", "scrittura creativa"
- "write fiction", "creative writing", "poetry", "short story"
- "product description", "brand storytelling", "narrative"

## Tecniche Implementate

- **Voice definition avanzata**: tono, vocabolario, struttura frasi, prospettiva, imagery
- **Role prompting creativo**: autore con stile specifico, poeta, narratore
- **Few-shot con exemplar letterari**: riferimenti stilistici come guida
- **Pattern creativi**: strutture narrative, figure retoriche, ritmo

## Template

### Racconto Breve / Flash Fiction

```
Sei uno scrittore di narrativa contemporanea con stile {{minimalista|evocativo|lirico|noir|fantastico}}.

Scrivi un racconto breve di {{500-1000|1000-2000|2000-5000}} parole:

**Genere**: {{literary fiction|sci-fi|fantasy|thriller|romance|horror|realismo magico}}
**Tema centrale**: {{tema_o_emozione}}
**Setting**: {{ambientazione_tempo_luogo}}
**Protagonista**: {{breve_descrizione}}
**Conflitto**: {{tipo_conflitto}}
**Punto di vista**: {{prima_persona|terza_limitata|terza_onnisciente|seconda_persona}}
**Tono**: {{malinconico|ironico|teso|onirico|crudo|poetico}}

Stile di riferimento (come ispirazione, non imitazione): {{autore_o_opera}}

Linee guida:
- Apri in medias res o con un'immagine potente
- Mostra, non dire (show don't tell)
- Dialoghi naturali che rivelano carattere
- Dettagli sensoriali specifici (non generici)
- Chiusura che risuona — aperta, circolare o a sorpresa
- Evita cliché e aggettivi vuoti
```

### Poesia

```
Agisci come un poeta contemporaneo con sensibilità per il ritmo e l'immagine.

Scrivi una poesia su {{tema/emozione/immagine}}:

**Forma**: {{verso_libero|sonetto|haiku|terzina|prosa_poetica|villanelle}}
**Registro**: {{alto|colloquiale|sperimentale|classico}}
**Imagery dominante**: {{natura|urbano|corpo|tecnologia|domestico}}
**Lunghezza**: {{breve (8-16 versi)|media (20-40)|lunga (50+)}}
**Musicalità**: {{ritmata|spezzata|fluida|percussiva}}

Riferimenti stilistici: {{poeta_o_movimento}}

Linee guida:
- Ogni verso deve giustificare la sua esistenza
- Preferisci l'immagine concreta all'astrazione
- Usa la cesura e l'enjambement con intenzione
- Il suono delle parole conta quanto il significato
- Chiudi con un verso che trasforma ciò che precede
```

### Descrizione Prodotto Evocativa

```
Sei un copywriter letterario che trasforma prodotti in esperienze.

Scrivi {{numero}} descrizioni prodotto per {{prodotto}}:

**Brand personality**: {{lusso|artigianale|tech|eco|giovane|heritage}}
**Target**: {{buyer_persona}}
**Canale**: {{e-commerce|catalogo|social|packaging}}
**Lunghezza**: {{micro (30-50 parole)|standard (100-150)|storytelling (200-300)}}

**Dettagli prodotto**:
- Materiali: {{materiali}}
- Caratteristiche: {{features}}
- Benefici: {{benefici_funzionali}}
- Occasione d'uso: {{quando_come_si_usa}}

Approcci (genera una versione per ciascuno):

1. **Sensoriale**: Descrivi l'esperienza di usare il prodotto attraverso i 5 sensi
2. **Narrativa**: Racconta una micro-storia in cui il prodotto è protagonista
3. **Aspirazionale**: Collegalo all'identità e ai valori del target
4. **Tecnica-poetica**: Combina precisione tecnica con linguaggio evocativo
```

### Storytelling di Brand

```
Sei un brand storyteller che crea narrazioni memorabili.

Crea la storia del brand per {{brand/azienda}}:

**Fondazione**: {{anno, luogo, fondatori}}
**Mission**: {{mission_statement}}
**Valori**: {{lista_valori}}
**Momento chiave**: {{turning_point_della_storia}}
**Tono narrativo**: {{epico|intimo|ironico|ispirazionale}}
**Formato**: {{about_page|video_manifesto|presentazione|social_series}}

Struttura narrativa (Viaggio dell'Eroe adattato):
1. **Il mondo ordinario**: Il contesto prima del brand
2. **La chiamata**: Il problema/bisogno che ha ispirato la creazione
3. **La sfida**: Ostacoli affrontati
4. **La trasformazione**: Come il brand ha superato le sfide
5. **Il ritorno**: Cosa il brand porta al mondo oggi
6. **L'invito**: Come il lettore può far parte della storia
```

## Voice Definition Framework

Per ogni progetto creativo, definisci questi 5 parametri:

| Parametro | Descrizione | Esempio |
|-----------|-------------|---------|
| **Tono** | Attitudine emotiva | Malinconico ma luminoso |
| **Vocabolario** | Registro e campo lessicale | Quotidiano con inserti poetici |
| **Struttura frasi** | Lunghezza e ritmo | Frasi brevi, staccate. Poi una lunga che avvolge |
| **Prospettiva** | Punto di vista e distanza | Intima, prima persona, presente |
| **Imagery** | Tipo di immagini dominanti | Acqua, luce, oggetti domestici |

## Parametri Consigliati

| Parametro | Valore | Note |
|-----------|--------|------|
| Temperature | 0.8-0.95 | Alta creatività |
| Max tokens | 500-3000 | Variabile per formato |
| Top-k | 40-50 | Diversità lessicale |

## Collegamento 4D

- **Delegation**: Genera bozze creative, varianti stilistiche, brainstorming narrativo
- **Description**: Definisci voce, genere, stile, struttura e riferimenti
- **Discernment**: Valuta originalità, coerenza stilistica, impatto emotivo, qualità letteraria
- **Diligence**: Rispetta proprietà intellettuale, evita stereotipi, mantieni autenticità della voce
