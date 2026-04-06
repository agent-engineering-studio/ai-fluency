# Data Cleaner Skill

Normalizza e pulisce dati testuali: nomi, email, indirizzi, numeri di telefono, date, duplicati. Produce output strutturato e regole di pulizia riutilizzabili.

## Trigger Phrases

- "pulisci questi dati", "normalizza nomi", "correggi indirizzi"
- "data cleaning", "fix email addresses", "normalize data"
- "rimuovi duplicati", "standardizza formato", "pulizia database"
- "clean CSV", "fix data quality", "data normalization"

## Tecniche Implementate

- **Pattern matching**: regex e regole per identificare formati non standard
- **Systematic prompting**: pipeline di pulizia strutturata step-by-step
- **Few-shot**: esempi di trasformazione input → output corretto
- **Data augmentation**: generazione di varianti normalizzate

## Template

### Pulizia Nomi e Contatti

```
Sei un data quality specialist. Pulisci e normalizza i seguenti record:

**Input** (formato CSV):
```
{{incolla_dati_CSV}}
```

**Regole di normalizzazione**:

Per i NOMI:
- Capitalizzazione corretta (Mario Rossi, non MARIO ROSSI o mario rossi)
- Gestisci prefissi (Dr., Ing., Prof.) — normalizza ma preserva
- Gestisci nomi composti (De Luca, Di Marco, Van Der Berg)
- Rimuovi spazi multipli e caratteri speciali non pertinenti
- Flag: nomi sospetti (numeri, caratteri insoliti, troppo corti)

Per le EMAIL:
- Lowercase tutto
- Rimuovi spazi
- Correggi errori comuni (gmial→gmail, hotmial→hotmail, @.com→@gmail.com)
- Valida formato: deve contenere @ e dominio valido
- Flag: email chiaramente invalide (test@test.com, asdf@asdf.com)

Per i TELEFONI:
- Normalizza al formato: {{+39 XXX XXX XXXX|+1 (XXX) XXX-XXXX|formato_locale}}
- Rimuovi caratteri non numerici extra
- Aggiungi prefisso internazionale se mancante (default: {{+39}})
- Flag: numeri con lunghezza non standard

Per gli INDIRIZZI:
- Capitalizzazione corretta per via/piazza/corso
- Abbreviazioni standard (Via, V.le, P.zza, C.so)
- Formato: {{Via Nome N°, CAP Città (Prov)}}
- Separa componenti se richiesto

**Output formato**:
| ID | Nome_Original | Nome_Clean | Email_Original | Email_Clean | Tel_Clean | Indirizzo_Clean | Flags |
```

### Deduplicazione

```
Identifica e gestisci i duplicati in questo dataset:

**Input**: {{dati_CSV_o_tabella}}

**Criteri di match**:
- Match esatto: {{campi_per_match_esatto}}
- Match fuzzy: {{campi_per_match_approssimativo}} (soglia similarità: {{0.8|0.9}})
- Campi da ignorare nel confronto: {{campi_da_ignorare}}

**Strategia di merge**:
- Mantieni il record più recente / più completo / con più campi valorizzati
- Per campi in conflitto: {{prendi_più_recente|prendi_più_lungo|flag_per_revisione}}

Output:
1. **Cluster duplicati**: gruppi di record che matchano
2. **Record master**: il record "vincente" per ogni cluster
3. **Merge report**: cosa è stato unito e come
4. **Confidence**: certezza del match per ogni cluster
5. **Review queue**: match con confidence < {{soglia}} per revisione manuale
```

### Pipeline di Pulizia Dati Generica

```
Agisci come un data engineer specializzato in data quality.

Analizza e pulisci questo dataset:

**Input**: {{formato_e_dati}}
**Colonne**: {{lista_colonne_con_tipo_atteso}}

Esegui questa pipeline:

### Step 1: Profiling
- Conteggio record totali
- Per ogni colonna: tipo, valori nulli (%), valori unici, min/max/media
- Anomalie evidenti

### Step 2: Null Handling
- Identifica pattern nei valori mancanti (random vs sistematici)
- Suggerisci strategia: {{rimuovi_riga|imputa_media|imputa_moda|valore_default|flag}}

### Step 3: Formato
- Standardizza formati date → {{YYYY-MM-DD}}
- Standardizza numeri → {{punto_decimale|virgola_decimale}}
- Trim spazi e caratteri invisibili
- Encoding: normalizza a UTF-8

### Step 4: Outlier Detection
- Identifica valori fuori range per campi numerici
- Identifica valori sospetti per campi categorici
- Classifica: errore_certo | sospetto | legittimo_ma_raro

### Step 5: Validazione
- Cross-check tra campi correlati (es. CAP ↔ Città)
- Validazione formato (email, telefono, codice fiscale)
- Business rules: {{regole_specifiche_del_dominio}}

### Step 6: Report
- Record puliti: {{N}} ({{%}})
- Record con warning: {{N}} — dettaglio
- Record da revisione manuale: {{N}} — dettaglio
- Regole di pulizia applicate (riutilizzabili)
```

## Parametri Consigliati

| Parametro | Valore | Note |
|-----------|--------|------|
| Temperature | 0.1 | Massima coerenza e precisione |
| Max tokens | 1000-3000 | Dipende dal volume dati |
| Format | CSV/JSON | Per import in sistemi |

## Collegamento 4D

- **Delegation**: Automatizza pulizia batch, genera regole riutilizzabili
- **Description**: Definisci regole di normalizzazione, formati target, soglie di qualità
- **Discernment**: Identifica anomalie genuine vs errori, valida risultati con campionamento
- **Diligence**: Preserva integrità dati, documenta trasformazioni, gestisci PII con attenzione
