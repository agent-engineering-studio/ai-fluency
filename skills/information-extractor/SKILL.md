# Information Extractor Skill

Estrae informazioni strutturate da testi non strutturati: documenti, fatture, email, OCR, contratti. Output in JSON, CSV o tabelle pronte per database/CRM.

## Trigger Phrases

- "estrai dati dal documento", "parse questo testo", "OCR to JSON"
- "estrai informazioni", "structured extraction", "document parsing"
- "extract data", "convert to JSON", "parse invoice"
- "estrai da contratto", "tabella da testo", "NER extraction"

## Tecniche Implementate

- **Pattern matching avanzato**: regex + NER per entità chiave
- **Step-by-step extraction**: decomposizione del documento in sezioni
- **Output pattern definition**: schema JSON/tabella definito a priori
- **Few-shot con template**: esempi di estrazione corretta come guida

## Template

### Estrazione da Fattura/Documento Commerciale

```
Sei un sistema OCR intelligente specializzato in documenti commerciali italiani.

Estrai tutte le informazioni dal seguente documento:

"""
{{testo_documento_o_OCR}}
"""

Output in formato JSON:

{
  "documento": {
    "tipo": "fattura|nota_credito|DDT|ordine|preventivo",
    "numero": "",
    "data": "YYYY-MM-DD",
    "valuta": "EUR"
  },
  "emittente": {
    "ragione_sociale": "",
    "partita_iva": "",
    "codice_fiscale": "",
    "indirizzo": "",
    "telefono": "",
    "email": "",
    "PEC": "",
    "codice_SDI": ""
  },
  "destinatario": {
    "ragione_sociale": "",
    "partita_iva": "",
    "codice_fiscale": "",
    "indirizzo": ""
  },
  "righe": [
    {
      "descrizione": "",
      "quantita": 0,
      "unita_misura": "",
      "prezzo_unitario": 0.00,
      "sconto_percentuale": 0,
      "aliquota_iva": 22,
      "importo": 0.00
    }
  ],
  "totali": {
    "imponibile": 0.00,
    "iva": 0.00,
    "totale_documento": 0.00
  },
  "pagamento": {
    "modalita": "",
    "scadenza": "YYYY-MM-DD",
    "IBAN": ""
  },
  "note": "",
  "confidence": 0.0-1.0,
  "fields_uncertain": ["campo1", "campo2"]
}

Regole:
- Se un campo non è presente nel documento, usa null
- Se un valore è ambiguo, includi in "fields_uncertain"
- Calcola e verifica la coerenza dei totali
```

### Estrazione da Email

```
Estrai le informazioni strutturate da questa email:

"""
{{testo_email}}
"""

{
  "email_metadata": {
    "from": "",
    "to": [""],
    "cc": [""],
    "date": "YYYY-MM-DD HH:MM",
    "subject": ""
  },
  "content": {
    "intent": "richiesta|risposta|informazione|reclamo|ordine|conferma",
    "summary": "{{riassunto_in_1-2_frasi}}",
    "action_items": [
      {
        "action": "{{cosa_fare}}",
        "assignee": "{{chi}}",
        "deadline": "{{quando}}",
        "priority": "alta|media|bassa"
      }
    ],
    "entities": {
      "persone": [""],
      "aziende": [""],
      "date_menzionate": [""],
      "importi": [""],
      "prodotti_servizi": [""],
      "luoghi": [""]
    },
    "sentiment": "positivo|negativo|neutro",
    "urgency": "bassa|media|alta|critica"
  },
  "attachments_mentioned": [""],
  "follow_up_needed": true|false
}
```

### Estrazione da Contratto/Documento Legale

```
Sei un paralegal digitale specializzato in estrazione di clausole contrattuali.

Analizza il seguente contratto/documento legale:

"""
{{testo_contratto}}
"""

Estrai in formato strutturato:

{
  "contratto": {
    "tipo": "{{tipo_contratto}}",
    "data_stipula": "",
    "durata": "",
    "scadenza": "",
    "rinnovo": "automatico|esplicito|nessuno"
  },
  "parti": [
    {
      "ruolo": "parte_A|parte_B|garante",
      "nome": "",
      "identificativo": "",
      "rappresentante": ""
    }
  ],
  "oggetto": "{{descrizione_sintetica}}",
  "corrispettivo": {
    "importo": "",
    "modalita_pagamento": "",
    "tempistiche": ""
  },
  "clausole_chiave": [
    {
      "tipo": "penale|recesso|confidenzialità|non_compete|forza_maggiore|garanzia",
      "sintesi": "{{riassunto_clausola}}",
      "articolo_riferimento": "",
      "implicazioni": "{{cosa_comporta_in_pratica}}"
    }
  ],
  "obblighi": {
    "parte_A": [""],
    "parte_B": [""]
  },
  "scadenze_e_milestone": [
    {"data": "", "evento": "", "responsabile": ""}
  ],
  "rischi_identificati": [""],
  "note_per_revisione": [""]
}

IMPORTANTE: Questa è un'estrazione informativa, NON costituisce parere legale.
```

### Estrazione Tabellare Generica

```
Estrai una tabella strutturata dal seguente testo non strutturato:

"""
{{testo}}
"""

**Colonne da estrarre**: {{lista_colonne}}
**Formato output**: {{CSV|JSON|Markdown_table}}

Per ogni riga estratta:
- Riporta solo dati esplicitamente presenti nel testo
- Usa null per campi non trovati
- Aggiungi colonna "source_line" con riferimento alla porzione di testo

Valida i risultati:
- Conteggio record estratti
- Completezza media dei campi
- Eventuali incongruenze
```

## Parametri Consigliati

| Parametro | Valore | Note |
|-----------|--------|------|
| Temperature | 0.1-0.2 | Massima precisione estrattiva |
| Max tokens | 1000-2000 | Dipende da complessità documento |
| Format | JSON/CSV | Per integrazione diretta |

## Collegamento 4D

- **Delegation**: Automatizza estrazione da documenti ripetitivi (fatture, email, form)
- **Description**: Definisci schema output, campi richiesti, regole di validazione
- **Discernment**: Valida completezza e coerenza dei dati estratti, gestisci ambiguità
- **Diligence**: Segnala incertezze, preserva dati sensibili, non sostituisce pareri professionali
