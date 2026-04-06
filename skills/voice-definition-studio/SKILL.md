# Voice Definition Studio Skill

Calibra e definisce la voce di un brand, persona o progetto per garantire coerenza stilistica in tutti i contenuti generati da AI. Gestisce tono, vocabolario, struttura frasi, prospettiva e imagery.

## Trigger Phrases

- "definisci il tono", "calibra la voce", "voice definition"
- "brand voice", "tone of voice", "stile comunicativo"
- "style guide", "writing guidelines", "voice calibration"
- "crea guida di stile", "definisci personalità brand", "tono editoriale"

## Tecniche Implementate

- **Voice definition framework**: 5 parametri (tono, vocabolario, struttura, prospettiva, imagery)
- **Few-shot style matching**: esempi di testo "on-brand" come riferimento
- **A/B voice testing**: confronto tra varianti stilistiche
- **Voice consistency checking**: verifica coerenza su output multipli

## Template

### Voice Definition Completa

```
Sei un brand strategist e linguista specializzato in voice & tone.

Crea una Voice Definition completa per {{brand/persona/progetto}}:

**Contesto**:
- Brand/Persona: {{nome}}
- Settore: {{settore}}
- Target audience: {{descrizione_audience}}
- Competitor: {{1-3_competitor_per_posizionamento}}
- Valori: {{lista_valori}}
- Personalità brand: {{3-5_aggettivi_che_descrivono_la_personalità}}

Genera la Voice Guide:

---

## 1. TONO (Tone)
**Definizione**: {{descrizione_del_tono_in_1-2_frasi}}

| Dimensione | Posizione (scala 1-10) | Note |
|------------|----------------------|------|
| Formale ↔ Informale | {{N}} | {{quando_varia}} |
| Serio ↔ Giocoso | {{N}} | {{quando_varia}} |
| Rispettoso ↔ Irriverente | {{N}} | {{quando_varia}} |
| Entusiasta ↔ Misurato | {{N}} | {{quando_varia}} |
| Tecnico ↔ Accessibile | {{N}} | {{quando_varia}} |

**Variazioni contestuali**:
- In caso di errore/problema: {{come_cambia_il_tono}}
- In momenti di celebrazione: {{come_cambia}}
- Con utenti nuovi vs esperti: {{come_si_adatta}}

## 2. VOCABOLARIO (Vocabulary)
**Registro**: {{alto|medio|colloquiale|misto}}

**Parole da USARE** (brand vocabulary):
- {{parola_1}}: perché e quando usarla
- {{parola_2}}: perché e quando usarla
[10-20 parole chiave del brand]

**Parole da EVITARE**:
- {{parola_1}}: perché e cosa usare al suo posto
- {{parola_2}}: perché e cosa usare al suo posto
[10-15 parole vietate]

**Glossario interno**:
| Termine | Significato | Uso corretto | Uso scorretto |
|---------|-------------|--------------|---------------|

## 3. STRUTTURA FRASI (Sentence Structure)
**Lunghezza media**: {{breve (5-12 parole)|media (12-20)|lunga (20-30)|mix}}
**Ritmo**: {{staccato|fluido|variabile|incalzante}}

**Pattern preferiti**:
- {{es. "Frase breve. Poi una più lunga che espande il concetto."}}
- {{es. "Domanda retorica? Risposta immediata."}}
- {{es. "Lista di tre: primo, secondo, terzo."}}

**Pattern da evitare**:
- {{es. "Frasi con più di 3 subordinate"}}
- {{es. "Passivo quando si può usare attivo"}}

## 4. PROSPETTIVA (Perspective)
**Persona grammaticale**: {{noi|tu|voi|impersonale|mix}}
**Distanza**: {{intima|amichevole|professionale|autorevole}}
**Punto di vista**: {{dal_brand|dal_cliente|neutro}}

**Esempi**:
- Noi: "Crediamo che ogni persona meriti..."
- Tu: "Immagina di poter..."
- Impersonale: "È possibile ottenere..."

## 5. IMAGERY & Figurative Language
**Metafore preferite**: {{campo_semantico_dominante}}
**Analogie**: {{da_dove_vengono — natura|tech|sport|quotidiano}}
**Emoji**: {{mai|raramente|con_parsimonia|liberamente}}
**Esclamazioni**: {{mai|raramente|quando_appropriato}}

---
```

### Voice Calibration Test

```
Testa la coerenza della voice su {{5-10}} scenari diversi:

**Voice guide di riferimento**: {{inserisci_o_riferisci_voice_guide}}

Genera una risposta per ciascun scenario, mantenendo la voice coerente:

1. **Email di benvenuto** a un nuovo cliente
2. **Risposta a un reclamo** serio
3. **Post social** per annunciare una novità
4. **FAQ** su un argomento tecnico
5. **Errore di sistema** — messaggio all'utente
6. **Newsletter** mensile — apertura
7. **Pagina About** — primo paragrafo
8. **Risposta a una recensione positiva**
9. **Comunicazione di un aumento prezzi**
10. **Onboarding** — primo messaggio nel prodotto

Per ogni risposta, annota:
- Come i 5 parametri voice si manifestano
- Eventuali adattamenti contestuali
- Coerenza complessiva (1-10)
```

### Voice Comparison (A/B)

```
Confronta due varianti stilistiche per {{contesto}}:

**Messaggio da comunicare**: {{contenuto}}
**Audience**: {{target}}

**Versione A** — Voice: {{descrizione_voice_A}}
[Genera testo]

**Versione B** — Voice: {{descrizione_voice_B}}
[Genera testo]

**Analisi comparativa**:
| Criterio | Versione A | Versione B |
|----------|-----------|-----------|
| Chiarezza | /10 | /10 |
| Engagement | /10 | /10 |
| Brand fit | /10 | /10 |
| Memorabilità | /10 | /10 |
| Appropriatezza | /10 | /10 |
| **Totale** | /50 | /50 |

**Raccomandazione**: {{quale_versione_e_perché}}
```

## Tipi di Voice Predefiniti

| Tipo | Tono | Vocabolario | Struttura | Prospettiva |
|------|------|-------------|-----------|-------------|
| **Professional** | Autorevole, misurato | Tecnico preciso | Media-lunga, strutturata | Noi/impersonale |
| **Conversational** | Caldo, diretto | Quotidiano, accessibile | Breve, naturale | Tu |
| **Inspirational** | Energico, visionario | Evocativo, ambizioso | Variabile, con picchi | Noi/tu |
| **Humorous** | Leggero, ironico | Colorato, sorprendente | Breve, con punch | Tu/noi |
| **Persuasive** | Sicuro, urgente | Benefici-oriented | Incalzante | Tu |

## Parametri Consigliati

| Parametro | Valore | Note |
|-----------|--------|------|
| Temperature | 0.6-0.7 | Coerenza con spazio per naturalezza |
| Max tokens | 500-2000 | Dipende dal deliverable |
| System prompt | Includi voice guide | Per coerenza su ogni output |

## Collegamento 4D

- **Delegation**: Genera contenuti on-brand automaticamente con voice guide nel system prompt
- **Description**: Definisci i 5 parametri voice in modo esplicito e misurabile
- **Discernment**: Valuta coerenza stilistica, naturalezza, appropriatezza al contesto
- **Diligence**: Mantieni consistency cross-canale, aggiorna la guide con l'evoluzione del brand
