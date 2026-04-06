# Sales Copy Writer Skill

Genera testi di vendita professionali combinando role prompting strutturato, framework di vendita e voice definition. Produce landing page, email di vendita, pitch deck copy e sales letter.

## Trigger Phrases

- "scrivi testo di vendita", "crea landing page copy", "genera sales letter"
- "email di vendita", "pitch copy", "pagina di vendita"
- "write sales copy", "conversion copy", "sales page"
- "funnel copy", "launch copy", "offerta commerciale"

## Tecniche Implementate

- **Role + context + output pattern**: combinazione triplice per massima efficacia
- **Voice definition**: calibrazione precisa su settore e audience
- **Copywriting formulas**: AIDA, PAS, POWER integrate nel flusso di vendita
- **Chain of thought**: decomposizione del percorso decisionale del cliente

## Template

### Landing Page Copy

```
Sei un conversion copywriter senior con esperienza in {{settore}}.
Hai generato oltre 500 landing page con tasso di conversione medio del 5%+.

Scrivi il copy completo per una landing page che vende {{prodotto/servizio}}:

**Prezzo**: {{prezzo}}
**Target**: {{cliente_ideale}}
**Pain points principali**: {{lista_3-5_problemi}}
**Benefici chiave**: {{lista_3-5_benefici}}
**USP**: {{unique_selling_proposition}}
**Social proof**: {{testimonianze/numeri/loghi_disponibili}}
**Garanzia**: {{tipo_garanzia}}

Struttura la landing page così:

1. **Hero Section**
   - Headline (max 10 parole, beneficio principale)
   - Sub-headline (espande la promessa)
   - CTA primaria
   - Immagine/video suggerito

2. **Problem Section**
   - 3 pain points con descrizione empatica
   - Agitazione: cosa succede se non si agisce

3. **Solution Section**
   - Presentazione del prodotto come soluzione
   - 3-5 benefici con icona + testo
   - Come funziona (3 step semplici)

4. **Social Proof**
   - 3 testimonianze formattate
   - Numeri chiave (clienti, risultati, rating)
   - Loghi/badge di fiducia

5. **Offerta & Pricing**
   - Cosa include (lista dettagliata)
   - Bonus se presenti
   - Prezzo con ancoraggio al valore
   - Garanzia

6. **FAQ**
   - 5-7 domande che risolvono obiezioni

7. **CTA Finale**
   - Recap dei benefici
   - Urgenza/scarsità se appropriato
   - Bottone CTA con microcopy

Per ogni sezione, fornisci il testo pronto per il design.
```

### Email Sequence di Vendita

```
Agisci come un email marketing strategist specializzato in sequenze di conversione.

Crea una sequenza di {{3-7}} email per vendere {{prodotto/servizio}}:

**Fase del funnel**: {{cold|warm|hot|post-webinar|post-trial}}
**Prezzo**: {{prezzo}}
**Target**: {{buyer_persona}}
**Tone of voice**: {{professionale|conversazionale|autorevole}}
**Sender persona**: {{nome, ruolo, background breve}}

Per ogni email fornisci:
- **Subject line** (+ 2 alternative per A/B test)
- **Preview text** (50-90 caratteri)
- **Corpo email** (formattato con paragrafi brevi, max 300 parole)
- **CTA** (testo del bottone + link placeholder)
- **Timing**: quando inviare (giorno/ora consigliati)
- **Obiettivo specifico** di questa email nella sequenza

Sequenza tipo:
- Email 1: Valore — insegna qualcosa, stabilisci autorità
- Email 2: Storia — case study o trasformazione cliente
- Email 3: Obiezione — anticipa e rispondi al dubbio principale
- Email 4: Social proof — testimonianze e risultati
- Email 5: Offerta — presenta con urgenza autentica
- Email 6: Reminder — ultimo giorno/posti
- Email 7: Chiusura — recap + FOMO gentile
```

### Sales Pitch (Presentazione Commerciale)

```
Sei un consulente di vendita B2B con esperienza in {{settore}}.

Scrivi lo script/copy per un pitch di vendita di {{durata_minuti}} minuti:

**Prodotto/servizio**: {{descrizione}}
**Interlocutore**: {{ruolo_decisore, azienda_tipo, dimensione}}
**Budget stimato**: {{range}}
**Competitor principale**: {{nome}}
**Vantaggio competitivo**: {{differenziatore}}

Struttura il pitch:
1. **Apertura** (30 sec): Domanda o dato che cattura attenzione
2. **Problema** (1-2 min): Descrivi il problema che conosci dal loro settore
3. **Soluzione** (2-3 min): Come il tuo prodotto risolve specificamente quel problema
4. **Demo/Proof** (2-3 min): Risultati concreti con clienti simili
5. **Differenziazione** (1 min): Perché voi e non il competitor
6. **Next step** (30 sec): CTA chiara (demo, trial, meeting)

Per ogni sezione includi:
- Script parlato (tono conversazionale)
- Note per il presentatore
- Possibili obiezioni e risposte
```

## Parametri Consigliati

| Parametro | Valore | Note |
|-----------|--------|------|
| Temperature | 0.6-0.7 | Precisione persuasiva |
| Max tokens | 1000-3000 | Contenuti lunghi |
| Iterazioni | 2-3 | Raffinamento progressivo |

## Collegamento 4D

- **Delegation**: Genera bozze complete di copy di vendita da brief strutturato
- **Description**: Definisci prodotto, audience, prezzo, obiezioni, tono e formato output
- **Discernment**: Valuta persuasività, chiarezza della proposta di valore, forza delle CTA
- **Diligence**: Verifica veridicità dei claim, compliance normativa, rispetto promesse
