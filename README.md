# fAI-da-te

I progetti dei miei video su YouTube, uno per video. Ogni progetto è un notebook Jupyter: apri il notebook, esegui le celle e guarda cosa succede.

| Video | Di cosa parla | Cartella | Notebook |
| --- | --- | --- | --- |
| [01 · JEV ha capito che non sono spazzatura](https://youtu.be/4q1LIqn7lTs) | Come funziona JEV. Usiamo Kev, un modello piccolo che prende decisioni. Nella seconda parte Kev guarda una webcam e capisce se stai usando il telefono. | [`esperimenti/01-jev/`](esperimenti/01-jev/README.md) | `how-jev-works.ipynb`, `kev-image.ipynb` |
| [02 · Come "vedono" i modelli di AI](https://youtu.be/sM4JRACbMVI) | Come "vedono" i modelli di linguaggio. Guardiamo cosa succede dentro il modello con un testo e con una foto. | [`esperimenti/02-come-vedono/`](esperimenti/02-come-vedono/README.md) | `llm-representation.ipynb` |
| [03 · Perché l'AI ci mette così tanto a rispondere](https://youtu.be/YrTGT7taiT8) | Come un modello scrive una risposta. Prima legge tutto il prompt (prefill), poi scrive un token alla volta (decode). Guardiamo la KV cache, la velocità e le richieste in parallelo. | [`esperimenti/03-kv-cache/`](esperimenti/03-kv-cache/README.md) | `prefill-decode.ipynb` |
| [04 · Quanti utenti regge un'AI in locale](https://youtu.be/rmtWDlBWdiM) | Quante persone può servire un Mac che esegue un modello, tutte insieme? Un load test: da 1 a 16 richieste in parallelo, con il tempo del primo token e la velocità per ogni utente. | [`esperimenti/04-load-test/`](esperimenti/04-load-test/README.md) | `load-test.ipynb` |

```
fAI-da-te/
├── esperimenti/  un progetto per video, numerato come il video
└── shared/     tutto quello che serve a più esperimenti; oggi le foto di esempio (data/) e il server della webcam (webcam/)
```

## Cosa serve

- Un Mac con chip Apple Silicon (M1 o più nuovo). I notebook usano la GPU del Mac (`mps` con PyTorch, oppure MLX).
- Una connessione a internet. Il primo avvio scarica i modelli da Hugging Face. Servono alcuni GB di spazio libero.
- [`uv`](https://docs.astral.sh/uv/) e `git`.
- Una camera: facoltativa. Senza camera usi le foto nella cartella `shared/data/imgs/`.

Installa `uv` e `git` con Homebrew:

```bash
brew install uv git
```

## Come iniziare

Usi il terminale solo due volte. Poi lavori nel notebook.

1. Scarica la repo ed entra nella cartella del progetto che vuoi provare:

   ```bash
   git clone https://github.com/pierpierpy/fAI-da-te
   cd fAI-da-te/esperimenti/01-jev        # oppure: esperimenti/02-come-vedono, esperimenti/03-kv-cache, esperimenti/04-load-test
   ```

2. Avvia JupyterLab:

   ```bash
   uv run jupyter lab
   ```

   Il primo avvio è lento: `uv` crea l'ambiente e scarica le librerie. Il browser si apre da solo.

3. Nel browser apri il notebook dal pannello a sinistra. Esegui le celle una dopo l'altra con `Shift + Invio`.

Per i dettagli, leggi il README del progetto.

## Webcam

La camera serve solo nelle sezioni "live" di `01-jev` e `02-come-vedono`. Il notebook la avvia da solo con `webcam.start()`.
Non devi usare il terminale per questo.

- Camera del Mac: `start()`. macOS chiede il permesso la prima volta.
- Telefono con l'app DroidCam: `start(url="http://<IP-DEL-TELEFONO>:4747/video")`.
- Il server ascolta solo su `127.0.0.1:8090`. Non ha password. Nessun altro computer può usarlo.

## Usi un agente AI?

Un agente (Kiro, Claude Code, Codex, ...) può preparare tutto per te. Digli di leggere [`AGENTS.md`](AGENTS.md).

## Licenze

- Il codice di questa repo usa la licenza MIT (vedi `LICENSE`).
- [Kev](https://github.com/jaredpalmer/kev) usa la licenza Apache-2.0. Il notebook lo scarica come dipendenza.
- I modelli Qwen e Kev hanno le loro licenze su Hugging Face. Leggile prima di usarli per altro.
