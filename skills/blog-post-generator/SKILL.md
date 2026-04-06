# Blog Post Generator Skill

Genera articoli blog completi con ideazione, struttura, bozza, ottimizzazione SEO e meta-contenuti. Copre l'intero workflow dalla keyword research alla pubblicazione.

## Trigger Phrases

- "scrivi articolo blog", "genera blog post", "crea contenuto per blog"
- "articolo SEO", "post ottimizzato", "content marketing"
- "write blog post", "SEO article", "blog content"
- "piano editoriale blog", "content strategy", "pillar content"

## Tecniche Implementate

- **Chain of thought**: decomposizione ideazione → ricerca → outline → bozza → SEO
- **Role prompting**: content strategist + SEO specialist + copywriter
- **Contextual prompting**: adattamento a settore, audience e intento di ricerca
- **Prompt chaining**: workflow multi-step per qualità ottimale

## Template

### Blog Post Completo

```
Sei un content strategist e SEO copywriter con esperienza in {{settore}}.

Crea un articolo blog completo su {{argomento}}:

**Keyword principale**: {{keyword}}
**Keyword secondarie**: {{lista_keyword_correlate}}
**Intento di ricerca**: {{informazionale|transazionale|navigazionale|commerciale}}
**Target reader**: {{descrizione_persona}}
**Lunghezza target**: {{800-1200|1500-2500|3000+}} parole
**Tone of voice**: {{autorevole|conversazionale|tecnico|ispirazionale}}
**Blog/Brand**: {{nome}} — {{breve_descrizione_editoriale}}

## Step 1: Struttura

**Titolo** (H1): [60-70 caratteri, include keyword, genera curiosità]
**Titoli alternativi**: [3 opzioni]
**Meta description**: [150-160 caratteri con keyword e CTA]
**URL slug**: [breve, con keyword, senza stop words]

## Step 2: Outline

- **Introduzione**: Hook + contesto + promessa del valore
- **H2: {{sezione_1}}**
  - H3: {{sottosezione}}
  - H3: {{sottosezione}}
- **H2: {{sezione_2}}**
  - H3: {{sottosezione}}
- [Ripeti per ogni sezione logica]
- **Conclusione**: Recap + CTA + next step per il lettore

## Step 3: Contenuto Completo

[Scrivi l'articolo completo con:]
- Paragrafi brevi (3-4 frasi max)
- Transizioni fluide tra sezioni
- Keyword inserite naturalmente (densità 1-2%)
- Dati, statistiche o esempi a supporto
- Almeno 1 lista puntata o numerata
- Internal link placeholder: [LINK: {{argomento_correlato}}]
- Immagine placeholder: [IMG: {{descrizione_immagine}}]

## Step 4: SEO Checklist

- [ ] Keyword nel titolo H1
- [ ] Keyword nella meta description
- [ ] Keyword nel primo paragrafo
- [ ] Keyword in almeno 1 H2
- [ ] Alt text suggeriti per immagini
- [ ] Schema markup suggerito (FAQ, HowTo, Article)
- [ ] Internal link suggestions
```

### Piano Editoriale Mensile

```
Agisci come un content strategist che pianifica contenuti per {{settore/brand}}.

Crea un piano editoriale di {{4|8|12}} articoli per il mese di {{mese}}:

**Pillar topics**: {{lista_macro_argomenti}}
**Target audience**: {{descrizione}}
**Obiettivi content**: {{traffico|lead|autorità|engagement}}
**Frequenza**: {{1|2|3}} post/settimana
**Competitor blog**: {{URL_competitor_opzionale}}

Per ogni articolo fornisci:
| # | Titolo | Keyword | Tipo | Funnel | Data |
|---|--------|---------|------|--------|------|
| 1 | [Titolo proposto] | [main keyword] | [how-to/listicle/guida/case-study/opinion] | [TOFU/MOFU/BOFU] | [data] |

Includi:
- Mix di contenuti TOFU (awareness), MOFU (consideration), BOFU (decision)
- Cluster di keyword correlate tra articoli
- Suggerimenti per internal linking tra i post
- 2-3 idee per contenuti evergreen vs trend/stagionali
```

### Ottimizzazione Post Esistente

```
Sei un SEO content editor.

Analizza e ottimizza questo articolo blog esistente:

**Testo attuale**: {{incolla_testo_o_URL}}
**Keyword target**: {{keyword}}
**Performance attuale**: {{posizione_SERP|traffico|bounce_rate}}
**Obiettivo**: {{migliorare_ranking|aumentare_CTR|ridurre_bounce}}

Fornisci:
1. **Analisi**: Punti di forza e debolezza SEO/contenuto
2. **Titolo ottimizzato**: 3 alternative migliori
3. **Meta description**: versione ottimizzata
4. **Struttura H2/H3**: riorganizzazione suggerita
5. **Contenuto mancante**: sezioni da aggiungere per completezza
6. **Quick wins**: 5 modifiche immediate per migliorare ranking
7. **Featured snippet opportunity**: formatta una sezione per snippet
```

## Parametri Consigliati

| Parametro | Valore | Note |
|-----------|--------|------|
| Temperature | 0.6 | Accuratezza contenutistica |
| Max tokens | 2000-4000 | Articoli lunghi |
| Iterazioni | 3 | Outline → bozza → revisione |

## Collegamento 4D

- **Delegation**: Genera outline, bozza e meta-contenuti SEO
- **Description**: Specifica keyword, audience, intento, lunghezza e struttura
- **Discernment**: Valuta qualità contenutistica, originalità, valore per il lettore
- **Diligence**: Verifica accuratezza fatti/dati, no plagio, SEO best practices aggiornate
