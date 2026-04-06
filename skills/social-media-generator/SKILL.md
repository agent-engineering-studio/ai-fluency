# Social Media Generator Skill

Genera post ottimizzati per piattaforme social (Twitter/X, Instagram, LinkedIn, Facebook, TikTok). Adatta formato, tono e lunghezza alle convenzioni di ciascuna piattaforma.

## Trigger Phrases

- "crea post social", "genera contenuto Instagram", "scrivi tweet"
- "post LinkedIn", "caption social", "piano editoriale social"
- "social media content", "generate social posts", "multi-platform content"
- "thread Twitter", "carousel Instagram", "LinkedIn article"

## Tecniche Implementate

- **Role prompting**: social media manager con expertise di piattaforma
- **Contextual prompting**: adattamento al formato specifico della piattaforma
- **Pattern matching**: rispetto delle convenzioni native (hashtag, mention, emoji)
- **Few-shot**: esempi di post ad alta performance come riferimento

## Template

### Post Multi-Piattaforma

```
Sei un social media manager esperto con track record di engagement elevato.

Crea {{numero}} varianti di post per promuovere {{argomento/prodotto/evento}}:

**Messaggio chiave**: {{core_message}}
**Pubblico target**: {{descrizione_audience}}
**Obiettivo**: {{awareness|engagement|conversione|traffico}}
**Tono brand**: {{professionale|casual|ispirazionale|educativo|divertente}}

Genera per ciascuna piattaforma:

### Twitter/X (max 280 caratteri)
- Hook in apertura
- Messaggio conciso
- CTA o domanda
- 1-3 hashtag rilevanti
- Emoji strategiche (max 2)

### Instagram (caption)
- Hook nella prima riga (visibile in preview)
- Corpo del testo (3-5 frasi)
- CTA
- Blocco hashtag (15-20, mix di popolari e di nicchia)
- Suggerimento per il visual

### LinkedIn
- Hook professionale
- Paragrafo di valore (insight, dato, esperienza)
- Lezione o takeaway
- Domanda per stimolare commenti
- 3-5 hashtag professionali

### Facebook
- Tono conversazionale
- Storia o contesto
- Domanda o sondaggio
- Link se appropriato
```

### Thread Twitter/X

```
Agisci come un esperto di thread virali su Twitter/X.

Crea un thread di {{5-15}} tweet su {{argomento}}:

**Angolo**: {{controintuitivo|educativo|storytelling|lista|caso_studio}}
**Target**: {{descrizione_audience}}

Regole:
- Tweet 1: Hook potente con promessa chiara (es. "Ho scoperto X. Ecco cosa ho imparato:")
- Tweet 2-N: Un concetto per tweet, progressione logica
- Ultimo tweet: Recap + CTA (follow, retweet, link)
- Ogni tweet deve funzionare anche isolato nel feed
- Usa numeri (1/, 2/, ...) per orientare il lettore
- Max 1 emoji per tweet
- Includi 1-2 tweet con dati/statistiche
```

### Carousel Instagram/LinkedIn

```
Sei un content designer specializzato in carousel ad alto engagement.

Progetta un carousel di {{8-12}} slide su {{argomento}}:

**Formato**: {{educativo|how-to|mito_vs_realtà|before_after|lista}}
**Brand colors**: {{colori}}
**Font style**: {{moderno|classico|bold}}

Per ogni slide fornisci:
- **Slide N**: [Titolo breve]
  - Testo principale (max 30 parole)
  - Elemento visivo suggerito
  - Note di design

Struttura consigliata:
- Slide 1: Cover con hook (domanda o affermazione bold)
- Slide 2-N: Contenuto (un punto per slide)
- Penultima: Recap/riassunto visivo
- Ultima: CTA + handle/profilo

Caption di accompagnamento: {{genera_caption}}
```

## Parametri Consigliati

| Parametro | Valore | Note |
|-----------|--------|------|
| Temperature | 0.8 | Creatività alta per engagement |
| Max tokens | 300-800 | Dipende dalla piattaforma |
| Format | Piattaforma-specifico | Rispettare limiti nativi |

## Collegamento 4D

- **Delegation**: Genera varianti multi-piattaforma da un singolo brief
- **Description**: Specifica piattaforma, audience, obiettivo, tono e formato
- **Discernment**: Valuta potenziale engagement, coerenza brand, rispetto algorithm best practices
- **Diligence**: Verifica hashtag appropriati, rispetto policy piattaforme, accuratezza informazioni
