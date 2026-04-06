# Video Script Writer Skill

Crea script video strutturati per YouTube, corsi online, presentazioni, reel/short e video corporate. Gestisce ritmo, hook, transizioni e CTA visive.

## Trigger Phrases

- "scrivi script video", "crea sceneggiatura", "genera script YouTube"
- "script per corso online", "video tutorial script", "script presentazione"
- "write video script", "YouTube script", "short-form video script"
- "script reel", "video corporate", "explainer video"

## Tecniche Implementate

- **Role prompting**: videomaker/sceneggiatore con competenze specifiche
- **Step-by-step prompting**: decomposizione in scene con timing
- **Voice definition**: adattamento al formato video (talking head, animazione, screencast)
- **Pattern matching**: strutture narrative testate per retention

## Template

### Script YouTube Long-Form

```
Sei uno sceneggiatore YouTube con esperienza in video che superano il 50% di retention.

Crea uno script completo per un video di {{durata}} minuti su {{argomento}}:

**Canale/Brand**: {{nome_canale}}
**Target viewer**: {{descrizione_audience}}
**Stile**: {{talking_head|voiceover|screencast|misto}}
**Tono**: {{educativo|intrattenimento|motivazionale|tecnico}}
**Obiettivo**: {{iscrizioni|vendita|awareness|educazione}}

Formato dello script:

## TITOLO VIDEO
[Proponi 3 opzioni con pattern: numero + beneficio, domanda, controintuitivo]

## THUMBNAIL CONCEPT
[Descrivi 2 concept per thumbnail con testo overlay]

## HOOK (0:00 - 0:30)
[Cattura attenzione nei primi 5 secondi. Usa: domanda provocatoria,
dato scioccante, promessa di valore, o contrasto before/after]

## INTRO (0:30 - 1:30)
[Presenta il topic, stabilisci credibilità, anticipa il valore del video.
Pattern: "In questo video scoprirai X, Y e Z"]

## CORPO
### Sezione 1: {{sottotema}} (1:30 - {{timestamp}})
**[PARLATO]**: Testo da leggere/parafrasare
**[VISIVO]**: Cosa mostrare a schermo
**[B-ROLL]**: Suggerimenti per cutaway
**[GRAFICA]**: Testi overlay o animazioni

### Sezione 2: {{sottotema}} ({{timestamp}} - {{timestamp}})
[Stesso formato]

[Ripeti per ogni sezione]

## RETENTION BUMPS
[Inserisci ogni 2-3 minuti: domande retoriche, cambi di energia,
anticipazioni di ciò che viene dopo]

## OUTRO (ultimi 60 sec)
**[RECAP]**: Riassumi i 3 takeaway principali
**[CTA]**: Iscrizione + video suggerito + commento
**[END SCREEN]**: Suggerimenti per card e end screen

## DESCRIZIONE VIDEO
[SEO-ottimizzata con keyword, timestamp, link]

## TAG SUGGERITI
[15-20 tag rilevanti]
```

### Script Reel/Short (< 60 sec)

```
Sei un creator specializzato in short-form content virale.

Crea {{numero}} script per reel/short su {{argomento}}:

**Piattaforma**: {{Instagram_Reels|TikTok|YouTube_Shorts}}
**Durata**: {{15|30|60}} secondi
**Format**: {{talking_head|voiceover|text_on_screen|trend_audio}}
**Hook style**: {{controverso|curiosità|trasformazione|lista_rapida}}

Per ogni script:

**HOOK (0-3 sec)**: [Frase/azione che blocca lo scroll]
**CORPO (3-{{X}} sec)**:
- Timestamp: [Cosa dire]
- Visivo: [Cosa mostrare]
**PAYOFF (ultimi 5 sec)**: [Conclusione + CTA]
**CAPTION**: [Testo per il post]
**AUDIO**: [Suggerimento musica/trend audio]
**HASHTAG**: [5-10 hashtag]
```

### Script Corso Online / Tutorial

```
Agisci come un instructional designer con esperienza in e-learning.

Crea lo script per una lezione di {{durata}} minuti su {{argomento}}:

**Corso**: {{nome_corso}}
**Lezione N°**: {{numero}} di {{totale}}
**Livello**: {{principiante|intermedio|avanzato}}
**Formato**: {{screencast|slides_voiceover|talking_head|misto}}
**Prerequisiti**: {{cosa_deve_sapere_lo_studente}}

## Obiettivi della Lezione
[3-5 learning objectives misurabili: "Alla fine di questa lezione saprai..."]

## Script

### Introduzione ({{durata}})
**[PARLATO]**: Collega alla lezione precedente, anticipa il valore
**[VISIVO]**: Slide con obiettivi

### Concetto 1: {{nome}} ({{durata}})
**[PARLATO]**: Spiegazione chiara con analogia
**[VISIVO]**: Diagramma/demo
**[ESERCIZIO]**: Pratica guidata

### Concetto 2: {{nome}} ({{durata}})
[Stesso formato]

### Demo Pratica ({{durata}})
**[PARLATO]**: Guida passo-passo
**[SCREEN]**: Azioni a schermo con evidenziazione
**[ERRORI COMUNI]**: Mostra e risolvi

### Recap & Assignment ({{durata}})
**[PARLATO]**: Riassumi i concetti chiave
**[COMPITO]**: Esercizio pratico da completare
**[PREVIEW]**: Anticipa la prossima lezione
```

## Parametri Consigliati

| Parametro | Valore | Note |
|-----------|--------|------|
| Temperature | 0.7 | Bilanciamento creatività/struttura |
| Max tokens | 1500-3000 | Script completi |
| Iterazioni | 2 | Hook + corpo separatamente |

## Collegamento 4D

- **Delegation**: Genera struttura e bozza completa dello script
- **Description**: Specifica formato, durata, tono, audience e obiettivo
- **Discernment**: Valuta ritmo, retention potenziale, chiarezza dei concetti
- **Diligence**: Verifica accuratezza contenuti, copyright musica/immagini, accessibilità
