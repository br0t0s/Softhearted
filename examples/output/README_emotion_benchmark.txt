# Emotion prompt benchmark scaffold

Questo file Python non esegue chiamate API da solo: prepara i pezzi principali per la tua pipeline.

Contiene:
1. `meta_prompt`: prompt da dare a un LLM per generare il dataset sintetico.
2. `brief`: configurazione del benchmark.
3. `states`: lista iniziale di stati emotivi.
4. `html_template`: template di report HTML standalone.

Uso tipico:
- usare `meta_prompt` per generare il dataset JSON;
- eseguire baseline vs skill sul dataset;
- salvare i risultati in `results.json` con campi come:
  `id, emotion_state, scenario, difficulty, baseline_score, baseline_reason, skill_score, skill_reason`;
- salvare `html_template` come `report.html` nella stessa cartella di `results.json`.
