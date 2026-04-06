# Agent Engineering Studio

Repository di skill Claude per il prompt engineering avanzato. Ogni skill implementa tecniche estratte dal libro *"Unlocking the Secrets of Prompt Engineering"* (ISBN 9781835083833) e le adatta al framework AI Fluency (4D: Delegation, Description, Discernment, Diligence).

## Struttura del Repository

```
agent-engineering-studio/
├── README.md
├── skills/
│   ├── content-creator/          # Copywriting con formule AIDA/PAS/FOMO/SMILE/POWER
│   ├── social-media-generator/   # Post per Twitter, Instagram, LinkedIn
│   ├── sales-copy-writer/        # Testi di vendita con role + context prompting
│   ├── video-script-writer/      # Script video strutturati
│   ├── blog-post-generator/      # Ideazione, bozza, SEO
│   ├── creative-writing-assistant/ # Fiction, poesia, descrizioni prodotto
│   ├── sentiment-analyzer/       # Analisi del sentiment su testi batch
│   ├── data-classifier/          # Categorizzazione email/documenti
│   ├── data-cleaner/             # Normalizzazione nomi/email/indirizzi
│   ├── information-extractor/    # Testo OCR → JSON strutturato
│   ├── role-prompt-designer/     # Progettazione ruoli esperti/collaborativi
│   └── voice-definition-studio/  # Calibrazione tono, stile, vocabolario
```

## Come usare le skill

Ogni cartella contiene un file `SKILL.md` con:
- **Descrizione**: cosa fa la skill e quando usarla
- **Trigger phrases**: frasi che attivano la skill
- **Template dei prompt**: template strutturati con placeholder
- **Esempi**: casi d'uso concreti
- **Parametri**: configurazioni per temperatura, tono, formato output

## Collegamento al Framework 4D

| Skill | Delegation | Description | Discernment | Diligence |
|-------|-----------|-------------|-------------|-----------|
| Content Creator | Automatizza la stesura | Formula + tono definiti | Valuta efficacia copy | Verifica accuratezza claim |
| Social Media Generator | Genera varianti multi-piattaforma | Adatta formato per canale | Seleziona il post migliore | Rispetta policy piattaforme |
| Sales Copy Writer | Produce bozze persuasive | Struttura con framework vendita | Misura potenziale conversione | Garantisce trasparenza |
| Video Script Writer | Crea script completi | Definisce ritmo e struttura | Valuta engagement | Verifica copyright |
| Blog Post Generator | Automatizza ricerca + bozza | Ottimizza per SEO | Giudica qualità contenuto | Controlla fonti |
| Creative Writing Assistant | Genera testi creativi | Definisce stile e voce | Valuta originalità | Rispetta proprietà intellettuale |
| Sentiment Analyzer | Analisi batch automatica | Output strutturato | Interpreta sfumature | Protegge dati sensibili |
| Data Classifier | Categorizza automaticamente | Schema classificazione chiaro | Verifica accuratezza | Gestisce edge case |
| Data Cleaner | Normalizza in batch | Regole di pulizia esplicite | Identifica anomalie | Preserva integrità dati |
| Information Extractor | Estrae da testo/OCR | Output JSON definito | Valida completezza | Gestisce errori |
| Role Prompt Designer | Progetta prompt per ruoli | Definisce competenze del ruolo | Valuta coerenza ruolo | Evita bias |
| Voice Definition Studio | Calibra voce e tono | Parametri voce espliciti | Giudica coerenza stilistica | Mantiene brand consistency |

## Tecniche di Prompt Engineering Implementate

- **Zero-shot / Few-shot prompting**: template con e senza esempi
- **Role prompting**: ruoli esperti, collaborativi, guida, fictional
- **Voice definition**: tono, vocabolario, struttura frasi, prospettiva
- **Copywriting formulas**: AIDA, PAS, FOMO, SMILE, POWER
- **Pattern matching**: linguistici, task, contestuali, di risposta
- **Chain of thought**: decomposizione step-by-step
- **Prompt chaining**: concatenazione di prompt per workflow complessi

## Licenza

Basato su tecniche da "Unlocking the Secrets of Prompt Engineering" (Packt, 2024) e framework AI Fluency (Anthropic, 2025).
