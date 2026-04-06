# Content Creator Skill

Genera contenuti di copywriting professionale utilizzando le formule persuasive classiche (AIDA, PAS, FOMO, SMILE, POWER). Combina role prompting, voice definition e output pattern per produrre testi ad alta conversione.

## Trigger Phrases

- "scrivi un copy", "crea contenuto persuasivo", "genera testo marketing"
- "usa formula AIDA", "applica PAS", "crea FOMO copy"
- "write marketing copy", "persuasive content", "copywriting"
- "landing page copy", "email marketing", "ad copy"

## Tecniche Implementate

- **Role prompting**: esperto copywriter con specializzazione settoriale
- **Copywriting formulas**: AIDA, PAS, FOMO, SMILE, POWER
- **Voice definition**: tono, vocabolario, struttura frasi calibrati sul brand
- **Few-shot prompting**: esempi di copy efficace come riferimento

## Template

### Formula AIDA (Attention - Interest - Desire - Action)

```
Sei un copywriter esperto con 15 anni di esperienza nel settore {{settore}}.

Scrivi un testo usando la formula AIDA per {{prodotto/servizio}}:

**Pubblico target**: {{descrizione_audience}}
**Tono**: {{professionale|conversazionale|ispirazionale|umoristico|persuasivo}}
**Canale**: {{email|landing_page|social|annuncio}}
**Lunghezza**: {{breve (50-100 parole)|media (150-300)|lunga (400-600)}}

Struttura il testo così:
1. ATTENTION: Apri con un hook che catturi l'attenzione in 1-2 frasi
2. INTEREST: Sviluppa l'interesse con dati, storie o problemi riconoscibili
3. DESIRE: Crea desiderio mostrando benefici concreti e trasformazione
4. ACTION: Chiudi con una CTA chiara e urgente

Esempi di riferimento per il tono:
{{inserire_1-2_esempi_di_copy_nel_tono_desiderato}}
```

### Formula PAS (Problem - Agitate - Solve)

```
Agisci come un copywriter specializzato in {{settore}} con focus sulla conversione.

Usa la formula PAS per {{prodotto/servizio}}:

**Problema principale del target**: {{pain_point}}
**Pubblico**: {{descrizione_audience}}
**Formato output**: {{paragrafi|bullet_points|email|post}}

1. PROBLEM: Identifica e descrivi il problema in modo che il lettore si riconosca
2. AGITATE: Amplifica le conseguenze del non agire — costi, frustrazioni, rischi
3. SOLVE: Presenta {{prodotto/servizio}} come la soluzione naturale e accessibile

Includi:
- Un headline con il pain point principale
- 2-3 punti di agitazione emotiva
- Transizione fluida verso la soluzione
- CTA finale con beneficio chiaro
```

### Formula FOMO (Fear of Missing Out)

```
Sei un esperto di marketing comportamentale specializzato in scarcity e urgency.

Crea un testo FOMO per {{offerta/evento}}:

**Scarsità reale**: {{quantità_limitata|tempo_limitato|accesso_esclusivo}}
**Social proof disponibile**: {{numero_clienti|testimonianze|dati}}
**Deadline**: {{data/ora_specifica}}
**Tono**: urgente ma autentico, mai manipolativo

Struttura:
1. Mostra cosa stanno ottenendo gli altri (social proof)
2. Evidenzia l'unicità dell'opportunità
3. Crea urgenza con deadline reale
4. Specifica cosa si perde non agendo
5. CTA con countdown o quantità residua
```

### Formula SMILE (Storytelling - Metaphor - Inspirational - Language - Emotion)

```
Agisci come uno storyteller di brand con background in narrativa e psicologia.

Crea un contenuto SMILE per {{brand/prodotto}}:

**Storia del brand**: {{breve_contesto}}
**Valori core**: {{lista_valori}}
**Emozione target**: {{ispirazione|appartenenza|nostalgia|ambizione|gratitudine}}
**Formato**: {{manifesto_brand|about_page|campagna_valoriale}}

1. STORYTELLING: Apri con una storia personale o del brand che crei connessione
2. METAPHOR: Usa una metafora potente che renda tangibile il concetto astratto
3. INSPIRATIONAL: Eleva il messaggio collegandolo a un ideale più grande
4. LANGUAGE: Usa linguaggio sensoriale e concreto — mostra, non dire
5. EMOTION: Chiudi con un picco emotivo che ispiri azione
```

### Formula POWER (Promise - Objection - Why - Evidence - Reward)

```
Sei un sales copywriter con competenze in psicologia della persuasione.

Crea un testo POWER per {{prodotto/servizio}}:

**Promessa principale**: {{beneficio_chiave}}
**Obiezioni comuni**: {{lista_obiezioni}}
**USP (Unique Selling Proposition)**: {{differenziatore}}
**Prove disponibili**: {{case_study|dati|testimonianze|certificazioni}}

1. PROMISE: Apri con la promessa più forte e specifica
2. OBJECTION: Anticipa e disinnesca la principale obiezione
3. WHY: Spiega perché questo funziona (meccanismo/metodo)
4. EVIDENCE: Presenta prove concrete (numeri, nomi, risultati)
5. REWARD: Chiudi con la visione della trasformazione e CTA
```

## Parametri Consigliati

| Parametro | Valore | Note |
|-----------|--------|------|
| Temperature | 0.7-0.8 | Creatività bilanciata con coerenza |
| Max tokens | 500-1500 | Dipende dal formato |
| Tono | Adattabile | Definire esplicitamente nel prompt |

## Collegamento 4D

- **Delegation**: Automatizza la stesura iniziale, mantieni il controllo sulla revisione e approvazione
- **Description**: Specifica formula, tono, audience, canale e lunghezza nel prompt
- **Discernment**: Valuta il copy prodotto contro metriche di efficacia (clarity, CTA strength, emotional resonance)
- **Diligence**: Verifica accuratezza dei claim, rispetto normative pubblicitarie, autenticità delle prove
