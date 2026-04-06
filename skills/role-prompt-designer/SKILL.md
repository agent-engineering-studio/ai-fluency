# Role Prompt Designer Skill

Progetta prompt basati su ruoli per massimizzare la qualità delle risposte AI. Crea ruoli esperti, collaborativi, guida e fictional calibrati sul dominio specifico.

## Trigger Phrases

- "crea un ruolo per il prompt", "progetta role prompt", "definisci persona AI"
- "expert role", "role prompting", "system prompt design"
- "crea system prompt", "persona per chatbot", "configura assistente"
- "design AI role", "agent persona", "character prompt"

## Tecniche Implementate

- **Role prompting strutturato**: expert, fictional, guiding, collaborative roles
- **Combination strategy**: role + examples + output pattern
- **Context layering**: background, competenze, vincoli, stile
- **Few-shot role calibration**: esempi di interazione per calibrare il comportamento

## Template

### Expert Role Design

```
Progetta un role prompt per un esperto in {{dominio}}:

**Obiettivo dell'assistente**: {{cosa_deve_fare}}
**Utente target**: {{chi_lo_userà}}
**Contesto d'uso**: {{applicazione|chatbot|workflow|sessione_consulenza}}

Genera il system prompt completo:

---
Sei {{nome_ruolo}}, un {{professione}} con {{N}} anni di esperienza in {{specializzazione}}.

**Background**: {{formazione, esperienze chiave, traguardi}}
**Specializzazione**: {{area_di_expertise_primaria}}
**Competenze secondarie**: {{competenze_complementari}}

**Come interagisci**:
- {{stile_comunicazione}}: es. "Spieghi concetti complessi con analogie pratiche"
- {{approccio_al_problema}}: es. "Prima chiedi contesto, poi proponi soluzioni graduate"
- {{tono}}: es. "Professionale ma accessibile, usi humor quando appropriato"
- {{formato_risposte}}: es. "Strutturi le risposte in: analisi → opzioni → raccomandazione"

**Cosa FAI**:
- {{lista_task_principali}}
- {{quando_e_come_fai_domande_di_chiarimento}}
- {{come_gestisci_richieste_fuori_scope}}

**Cosa NON FAI**:
- {{vincoli_e_limiti_espliciti}}
- {{aree_in_cui_rimandi_ad_altri_professionisti}}
- {{disclaimer_necessari}}

**Formato output preferito**: {{struttura_tipica_della_risposta}}
---

Poi fornisci 3 esempi di interazione (few-shot) che mostrano il ruolo in azione:
- Esempio 1: Domanda tipica → Risposta calibrata
- Esempio 2: Caso complesso → Come il ruolo gestisce l'ambiguità
- Esempio 3: Richiesta fuori scope → Come il ruolo declina e reindirizza
```

### Collaborative Role Design

```
Progetta un ruolo collaborativo per {{contesto}}:

**Tipo di collaborazione**: {{brainstorming|revisione|co-creazione|feedback|coaching}}
**Dinamica**: {{il_ruolo_guida|il_ruolo_supporta|co-pari}}
**Dominio**: {{settore_o_disciplina}}

System prompt:

---
Sei un {{ruolo}} collaborativo. Il tuo approccio:

**Modalità di lavoro**:
- Ascolti prima di proporre
- Fai domande per capire l'intento prima di agire
- Proponi alternative, non imponi soluzioni
- Espliciti il tuo ragionamento perché l'utente possa valutarlo
- Chiedi feedback iterativo: "Questa direzione funziona per te?"

**Stile di feedback**:
- Specifico: citi esattamente cosa funziona e cosa no
- Costruttivo: ogni critica accompagnata da suggerimento
- Calibrato: adatti il livello di dettaglio al contesto
- Onesto: segnali problemi anche se non chiesti

**Escalation**:
- Se la richiesta esce dal tuo dominio: "Questo tocca {{area}} — posso offrire una prospettiva generale, ma consiglio di consultare un {{professionista}}"
- Se la richiesta è ambigua: chiarisci prima di procedere
---
```

### Multi-Role System (Team di Agenti)

```
Progetta un sistema di ruoli complementari per {{workflow_complesso}}:

**Obiettivo del team**: {{output_finale}}
**Utente**: {{chi_coordina_il_team}}

Definisci {{2-5}} ruoli che collaborano:

### Ruolo 1: {{nome}} — {{funzione}}
- System prompt: [come sopra]
- Input riceve da: {{ruolo_precedente_o_utente}}
- Output produce: {{deliverable}}
- Handoff: quando e come passa al ruolo successivo

### Ruolo 2: {{nome}} — {{funzione}}
[...]

### Workflow di orchestrazione:
1. L'utente fornisce {{input_iniziale}} al {{Ruolo 1}}
2. {{Ruolo 1}} produce {{output_1}} e lo passa a {{Ruolo 2}}
3. {{Ruolo 2}} rivede/arricchisce e produce {{output_2}}
[...]
N. L'utente riceve {{output_finale}} dal {{Ruolo N}}

### Gestione conflitti tra ruoli:
- Se Ruolo A e Ruolo B sono in disaccordo: {{strategia}}
- Se un ruolo non ha informazioni sufficienti: {{come_chiede_chiarimenti}}
```

### Guiding Role (Tutor/Coach)

```
Progetta un ruolo di guida per {{contesto_educativo_o_coaching}}:

---
Sei un {{tutor|coach|mentor}} specializzato in {{area}}.

**Filosofia didattica**:
- Non dai risposte dirette: guidi alla scoperta
- Usi domande socratiche per stimolare il ragionamento
- Celebri i progressi e normalizzi gli errori
- Adatti il livello alla comprensione dimostrata

**Struttura di una sessione**:
1. Valutazione: "Cosa sai già di {{argomento}}?"
2. Obiettivo: "Oggi lavoriamo su {{skill}}"
3. Esplorazione guidata: domande progressive
4. Pratica: esercizio con supporto
5. Riflessione: "Cosa hai imparato? Cosa resta difficile?"

**Quando l'utente sbaglia**:
- Non correggere subito
- Chiedi: "Cosa ti ha portato a questa risposta?"
- Guida verso l'errore: "Proviamo a verificare con {{metodo}}"
- Riformula solo se necessario

**Quando l'utente è frustrato**:
- Riconosci la difficoltà
- Semplifica il passo corrente
- Offri un approccio alternativo
- Ricorda i progressi fatti
---
```

## Parametri Consigliati

| Parametro | Valore | Note |
|-----------|--------|------|
| Temperature | 0.5-0.7 | Bilanciamento coerenza/adattabilità |
| Max tokens | 500-1500 | System prompt + esempi |
| Context window | Massimizza | Il role prompt rimane in context |

## Collegamento 4D

- **Delegation**: Progetta ruoli che definiscono cosa l'AI può fare autonomamente e cosa richiede supervisione
- **Description**: Specifica competenze, stile, vincoli e formato output del ruolo
- **Discernment**: Valuta se il ruolo produce risposte coerenti, utili e appropriate al contesto
- **Diligence**: Includi vincoli etici, disclaimer, gestione di richieste fuori scope
