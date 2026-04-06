# Data Classifier Skill

Classifica e categorizza testi, email, documenti, ticket e feedback in categorie predefinite o generate automaticamente. Supporta classificazione singola, multi-label e gerarchica.

## Trigger Phrases

- "classifica questi dati", "categorizza email", "etichetta documenti"
- "classifica ticket", "smista feedback", "triage automatico"
- "classify data", "categorize emails", "label documents"
- "auto-tag", "document classification", "text categorization"

## Tecniche Implementate

- **Few-shot classification**: esempi per categoria come guida
- **Systematic prompting**: schema di classificazione strutturato
- **Zero-shot classification**: classificazione senza esempi per nuove categorie
- **Chain of thought**: ragionamento esplicito per classificazioni ambigue

## Template

### Classificazione con Categorie Predefinite

```
Sei un sistema di classificazione testi esperto e preciso.

Classifica il seguente testo in UNA delle categorie fornite:

**Testo**: """{{testo_da_classificare}}"""

**Categorie disponibili**:
1. {{categoria_1}}: {{breve_descrizione}}
2. {{categoria_2}}: {{breve_descrizione}}
3. {{categoria_3}}: {{breve_descrizione}}
4. {{categoria_4}}: {{breve_descrizione}}
[...]

**Output formato JSON**:
{
  "text_id": "{{id}}",
  "category": "{{categoria_assegnata}}",
  "confidence": 0.0-1.0,
  "reasoning": "{{motivazione_breve}}",
  "alternative_category": "{{seconda_scelta_se_ambiguo}}",
  "alternative_confidence": 0.0-1.0
}

Regole:
- Se il testo non rientra chiaramente in nessuna categoria, assegna "altro" con confidence < 0.5
- Se potrebbe appartenere a più categorie, indica la principale e l'alternativa
- Spiega sempre brevemente il ragionamento
```

### Classificazione Multi-Label

```
Classifica il seguente testo assegnando TUTTE le etichette applicabili:

**Testo**: """{{testo}}"""

**Etichette possibili**: {{lista_etichette}}

**Soglia di applicazione**: assegna un'etichetta solo se la confidence è ≥ {{0.5|0.7|0.8}}

Output:
{
  "text_id": "{{id}}",
  "labels": [
    {"label": "{{etichetta}}", "confidence": 0.9},
    {"label": "{{etichetta}}", "confidence": 0.7}
  ],
  "primary_label": "{{etichetta_dominante}}",
  "summary": "{{riassunto_in_1_frase}}"
}
```

### Classificazione Batch (Email/Ticket)

```
Sei un sistema di triage automatico per {{email_support|ticket_helpdesk|feedback_clienti}}.

Classifica questi {{numero}} elementi:

{{lista_testi_con_ID}}

**Schema di classificazione**:

| Categoria | Sottocategoria | Priorità | Routing |
|-----------|---------------|----------|---------|
| {{Bug/Problema tecnico}} | {{login, performance, crash, UI}} | {{P1-P4}} | {{team_dev}} |
| {{Richiesta info}} | {{pricing, features, onboarding}} | {{P3-P4}} | {{team_sales}} |
| {{Reclamo}} | {{servizio, prodotto, fatturazione}} | {{P1-P2}} | {{team_cx}} |
| {{Suggerimento}} | {{feature_request, miglioramento}} | {{P3-P4}} | {{team_product}} |
| {{Altro}} | {{spam, non_pertinente}} | {{P4}} | {{ignore}} |

Per ogni elemento:
| ID | Categoria | Sottocategoria | Priorità | Routing | Sentiment | Riassunto |
|----|-----------|---------------|----------|---------|-----------|-----------|

Report aggregato:
- Distribuzione per categoria
- Top 3 issue per frequenza
- Elementi ad alta priorità che richiedono azione immediata
```

### Generazione Automatica di Categorie

```
Analizza questi {{numero}} testi e identifica le categorie naturali che emergono:

{{lista_testi}}

Step 1: Leggi tutti i testi e identifica i temi ricorrenti
Step 2: Proponi uno schema di {{3-7}} categorie con:
  - Nome categoria
  - Descrizione (1 frase)
  - Parole chiave tipiche
  - Frequenza stimata (%)

Step 3: Classifica ogni testo nello schema proposto

Step 4: Valuta lo schema:
  - Copertura: % testi classificati con confidence > 0.7
  - Bilanciamento: distribuzione tra categorie
  - Chiarezza: overlap tra categorie (ideale: < 10%)
  - Suggerimenti per raffinare lo schema
```

## Parametri Consigliati

| Parametro | Valore | Note |
|-----------|--------|------|
| Temperature | 0.1-0.3 | Massima coerenza classificatoria |
| Max tokens | 200-1000 | Dipende da batch size |
| Format | JSON/Tabella | Per automazione |

## Collegamento 4D

- **Delegation**: Automatizza triage, routing e tagging di grandi volumi di testo
- **Description**: Definisci schema di classificazione, soglie, regole di routing
- **Discernment**: Valuta accuratezza della classificazione, gestisci casi ambigui
- **Diligence**: Documenta criteri, gestisci bias, proteggi informazioni sensibili nei testi
