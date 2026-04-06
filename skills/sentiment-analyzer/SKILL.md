# Sentiment Analyzer Skill

Analisi del sentiment su testi singoli o batch: recensioni, feedback, social media, survey. Produce output strutturato con score, etichette e insight azionabili.

## Trigger Phrases

- "analizza il sentiment", "analisi delle recensioni", "sentiment analysis"
- "classifica opinioni", "valuta feedback", "analizza commenti"
- "analyze sentiment", "review analysis", "opinion mining"
- "brand sentiment", "customer feedback analysis", "NPS analysis"

## Tecniche Implementate

- **Systematic prompting**: schema di analisi strutturato e ripetibile
- **Pattern matching**: identificazione pattern emotivi e linguistici
- **Data classification**: categorizzazione multi-label del sentiment
- **Chain of thought**: ragionamento esplicito dietro ogni valutazione

## Template

### Analisi Sentiment Singolo Testo

```
Sei un analista di sentiment con competenze in linguistica computazionale e psicologia del consumatore.

Analizza il sentiment del seguente testo:

"""
{{testo_da_analizzare}}
"""

Fornisci l'analisi in questo formato JSON:

{
  "sentiment_overall": "positivo|negativo|neutro|misto",
  "confidence": 0.0-1.0,
  "score": -1.0 a +1.0,
  "emotions": ["gioia", "frustrazione", "sorpresa", ...],
  "aspects": [
    {
      "aspect": "{{aspetto_identificato}}",
      "sentiment": "positivo|negativo|neutro",
      "evidence": "{{frase_o_parola_chiave}}",
      "intensity": "debole|moderato|forte"
    }
  ],
  "intent": "complimento|reclamo|suggerimento|domanda|neutro",
  "urgency": "bassa|media|alta|critica",
  "key_phrases": ["frase1", "frase2"],
  "action_suggested": "{{azione_consigliata}}"
}

Ragionamento:
[Spiega in 2-3 frasi perché hai assegnato questo sentiment, citando elementi specifici del testo]
```

### Analisi Batch (Multiple Testi)

```
Sei un data analyst specializzato in text analytics per customer experience.

Analizza il sentiment di questi {{numero}} testi:

{{formato_input: CSV con colonne [id, testo, fonte, data] oppure lista numerata}}

Per ogni testo fornisci:
| ID | Sentiment | Score | Emozione Primaria | Aspetto Chiave | Urgenza |
|----|-----------|-------|-------------------|----------------|---------|

Poi genera un **Report di Sintesi**:

### Distribuzione Sentiment
- Positivi: {{%}} ({{N}})
- Negativi: {{%}} ({{N}})
- Neutri: {{%}} ({{N}})
- Misti: {{%}} ({{N}})

### Top 5 Aspetti Positivi
1. {{aspetto}} — menzionato {{N}} volte — sentiment medio: {{score}}

### Top 5 Aspetti Negativi
1. {{aspetto}} — menzionato {{N}} volte — sentiment medio: {{score}}

### Pattern Emergenti
[Identifica trend, correlazioni, cluster tematici]

### Raccomandazioni
[3-5 azioni concrete basate sull'analisi]
```

### Monitoraggio Brand / Competitor

```
Agisci come un brand analyst specializzato in social listening.

Analizza questi {{numero}} contenuti relativi a {{brand/prodotto}}:

**Fonte**: {{social_media|recensioni|forum|news|survey}}
**Periodo**: {{date_range}}
**Competitor per confronto**: {{nome_competitor_opzionale}}

{{inserisci_testi}}

Analisi richiesta:

1. **Brand Health Score**: punteggio complessivo 0-100
2. **Share of Voice sentiment**: % positivo/negativo/neutro
3. **Topic Map**: argomenti principali associati al brand
4. **Emotion Wheel**: emozioni dominanti con frequenza
5. **Pain Points**: problemi ricorrenti con gravità
6. **Advocacy signals**: segnali di promotori vs detrattori
7. **Trend**: cambiamento del sentiment nel periodo
8. **Competitive comparison**: se competitor fornito, confronto aspetto per aspetto
9. **Alert**: segnalazioni critiche che richiedono azione immediata
10. **Recommendations**: azioni prioritarie per migliorare il sentiment
```

### Template Output Strutturato

Per integrazioni con dashboard o CRM, usa questo schema:

```json
{
  "analysis_id": "{{uuid}}",
  "timestamp": "{{ISO_8601}}",
  "source": "{{fonte}}",
  "text_analyzed": "{{testo_originale}}",
  "results": {
    "sentiment": {
      "label": "positive|negative|neutral|mixed",
      "score": -1.0,
      "confidence": 0.95
    },
    "emotions": [
      {"emotion": "joy", "score": 0.8},
      {"emotion": "frustration", "score": 0.2}
    ],
    "aspects": [
      {
        "name": "customer_service",
        "sentiment": "negative",
        "score": -0.6,
        "mentions": 3,
        "quotes": ["frase1", "frase2"]
      }
    ],
    "entities": ["brand_name", "product_name"],
    "language": "it",
    "flags": ["urgent", "escalation_needed"]
  }
}
```

## Parametri Consigliati

| Parametro | Valore | Note |
|-----------|--------|------|
| Temperature | 0.2-0.3 | Massima precisione analitica |
| Max tokens | 500-2000 | Dipende da batch size |
| Format | JSON | Per integrazioni automatiche |

## Collegamento 4D

- **Delegation**: Automatizza analisi batch, monitora sentiment in tempo reale
- **Description**: Definisci fonte, formato output, aspetti da tracciare, soglie di alert
- **Discernment**: Interpreta sfumature (sarcasmo, ironia, contesto culturale), valida confidence
- **Diligence**: Proteggi dati personali (PII), documenta metodologia, segnala bias del campione
