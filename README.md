# Polly for the M-VAVE FM-1

> **This is a version of Polly for the M-Vave SMK-37 Pro.** It builds on
> [genkigenki/fm1-polly](https://github.com/genkigenki/fm1-polly) (branch `smk37`, Polly 0.4.1) and adds the changes
> listed in [What this version changes](#what-this-version-changes). To install it, try the emulator or read the
> guide, see [smk37-extras/](smk37-extras/README.md). The original Polly README follows further down.
>
> **Esta é uma versão do Polly para o M-Vave SMK-37 Pro.** Ela parte do port de
> [genkigenki/fm1-polly](https://github.com/genkigenki/fm1-polly) (branch `smk37`, Polly 0.4.1) e acrescenta as
> mudanças listadas em [O que muda nesta versão](#o-que-muda-nesta-versão). Para instalar, usar o emulador ou ler o
> guia em português, veja [smk37-extras/](smk37-extras/README.md). O texto em inglês mais abaixo é o README
> original do Polly.

## What this version changes

Every change applies only to the SMK-37 build (`BOARD_SMK37`). The FM-1 build keeps its own names.

| Change | Details |
| --- | --- |
| **The SMK-37's names on screen** | The screen uses the names printed on the SMK-37: PATCH, SCALE, PARA, NOTE REPEAT, CHORD, GLOBE, BT, SEQ PLAY, SEQ REC and K2–K8. Before, it showed the FM-1's (HOME, SEL, EDIT, LFO, ENV, GLO, SAVE, PLAY, REC, SELECT, KNOB 1–4). This covers the footers, the help cards and the messages. The table is in `firmware/src/app/btn_names.h`. |
| **A screen that needs no manual** | On every page, each column of the knob strip shows the knob that sets it (K5–K8). KNOB BANK, FADER BANK, `<` and `>` show a help card when held for a second, like the other buttons, and act on release. The KNOB BANK card explains the pad map, including pad 8 (P1–P8 / P9–P16). K1 shows "VOLUME nn%". |
| **Free play** | Top pad 7: the band stops and the 37 keys play one of the 128 GM sounds (K5; only that is kept). The screen names the note, the interval or the chord, and draws it on a grand staff with clefs, ledger lines, sharps or flats by the chord's key and 8va. K6 volume, K7 staff on/off, K8 spelling; nothing else changes. From smk37.3 it also sends the notes, the wheels, the sound and the volume over USB MIDI, on channel 1. |
| **Three screen themes** | Light (the original), dark and **neon** (near black with cyan, magenta and amber, after genkigenki.github.io/smk37). To switch: GLOBE, `>`, K5. The choice is saved with the project. |
| **SMK-37 emulator in the browser** | `web/emu/smk37.html` draws the SMK-37's panel (37 velocity keys, 16 coloured pads, faders, wheels, K1–K8) and runs the same firmware built for WebAssembly. It takes the mouse, the computer keyboard and a MIDI keyboard, and the page is in English and Portuguese. Build it with `BOARD=smk37 sh web/emu/build.sh`. |
| **Local installer** | `smk37-extras/Abrir instalador.bat` writes this build over USB-MIDI from Chrome or Edge. genkigenki's installer only writes the firmwares in its own catalogue. |
| **CI on GitHub Actions** | `.github/workflows/smk37.yml` builds the FM-1 and SMK-37 images and runs the tests, including `tests/scenarios/smk37/help.polly`. It also takes screenshots of every screen in the three themes and builds the emulator. The ready firmware comes out as an artifact. |
| **Beginner's guide** | With a key guide for the SMK-37, in English (`smk37-extras/docs/Polly-SMK37-beginners-guide.pdf`) and Portuguese (`smk37-extras/docs/Guia-Polly-SMK37-iniciantes.pdf`). |

Tested on an SMK-37 Pro (v0.4.1-smk37.3, Free play and its USB MIDI included). Unofficial firmware: use it at your own risk. To go back to the stock firmware, use M-Vave's M-UPGRADE
with `SMK-37 Pro_016.fwsc`.

## O que muda nesta versão

Todas as mudanças valem só para o build do SMK-37 (`BOARD_SMK37`). O build do FM-1 continua com os nomes dele.

| Mudança | Detalhes |
| --- | --- |
| **Nomes do SMK-37 na tela** | A tela usa os nomes impressos no SMK-37: PATCH, SCALE, PARA, NOTE REPEAT, CHORD, GLOBE, BT, SEQ PLAY, SEQ REC, K2–K8. Antes ela mostrava os do FM-1 (HOME, SEL, EDIT, LFO, ENV, GLO, SAVE, PLAY, REC, SELECT, KNOB 1–4). Isso vale para os rodapés, os cartões de ajuda e os avisos. A tabela fica em `firmware/src/app/btn_names.h`. |
| **Tela que dispensa manual** | Cada coluna da faixa de knobs mostra qual knob a controla (K5–K8), em todas as páginas. KNOB BANK, FADER BANK, `<` e `>` mostram um cartão de ajuda quando segurados por 1 segundo, como os outros botões, e agem ao soltar. O cartão do KNOB BANK explica o mapa dos pads, inclusive o pad 8 (P1–P8 / P9–P16). O K1 mostra "VOLUME nn%". |
| **Modo livre (Free play)** | Pad 7 de cima: a banda para e as 37 teclas tocam um dos 128 timbres GM (K5; só ele fica salvo). A tela mostra o nome da nota, do intervalo ou do acorde e desenha numa pauta dupla com claves, linhas suplementares, ♯/♭ pelo tom do acorde e 8va. K6 volume, K7 partitura on/off, K8 acidentes; nada mais muda. A partir da smk37.3, também envia as notas, as rodas, o timbre e o volume por MIDI USB, no canal 1. |
| **Três temas de tela** | Claro (o original), escuro e **neon** (fundo quase preto com ciano, magenta e âmbar, inspirado em genkigenki.github.io/smk37). Para trocar: GLOBE, `>`, K5. A escolha fica salva no projeto. |
| **Emulador do SMK-37 no navegador** | `web/emu/smk37.html` desenha o painel do SMK-37 (37 teclas com velocity, 16 pads coloridos, faders, rodas, K1–K8) e roda o mesmo firmware compilado para WebAssembly. Aceita mouse, teclado do PC e teclado MIDI, e a página está em português e em inglês. Gerar com `BOARD=smk37 sh web/emu/build.sh`. |
| **Instalador local** | `smk37-extras/Abrir instalador.bat` grava este build pelo USB-MIDI do Chrome ou do Edge. O instalador do genkigenki só grava os firmwares do catálogo dele. |
| **CI no GitHub Actions** | `.github/workflows/smk37.yml` compila os builds do FM-1 e do SMK-37 e roda os testes, incluindo `tests/scenarios/smk37/help.polly`. Também tira capturas de todas as telas nos três temas e gera o emulador. O firmware pronto sai como artefato. |
| **Guia para iniciantes** | Com o guia de teclas do SMK-37, em português (`smk37-extras/docs/Guia-Polly-SMK37-iniciantes.pdf`) e em inglês (`smk37-extras/docs/Polly-SMK37-beginners-guide.pdf`). |

Testado num SMK-37 Pro (v0.4.1-smk37.3, com o modo livre e o MIDI por USB). Firmware não oficial: use por sua conta e risco. Para voltar ao firmware original, use o M-UPGRADE da
M-Vave com o `SMK-37 Pro_016.fwsc`.

---

Polly is a pocket arranger for the M-VAVE FM-1. It's inspired by the Yamaha QY70. A style plays a band of eight
instruments, and the chords you play steer it. The sounds come from the General MIDI set of
[Sonivox EAS](https://github.com/EmbeddedSynth/sonivox). MIDI in plays them too, so Polly also works as a
General MIDI sound module. Polly is built on the platform layer of [Felucca](https://github.com/hugelton/Felucca).

Install it, learn it or try it in the browser on [Polly's site](https://charlesvestal.github.io/fm1-polly/).

- Start with [School](docs/course/README.md). It has ten short lessons, and each one comes with a video.
- For all the details, see [MANUAL.md](MANUAL.md). For the words and the common tasks on one page, see its
  [cheat sheet](MANUAL.md#cheat-sheet).
- **M-Vave SMK-37:** see [SMK-37 instructions](SMK37.md). Until this project's releases include SMK-37 packages, unofficial builds can be installed with the web installer: https://genkigenki.github.io/smk37/

## The words

A **song** is a list of **sections**. Each section plays a chord **progression** a set number of times. There
are 16 progressions, P1 to P16. Each **style** has two **grooves**, Groove A and Groove B, and each section plays
one of them in the song's style. The style's eight **instruments** are D1, D2, PC, BA and C1–C4. Two **melodies**, M1
and M2, run along the sections.

## Good to know

**Your grooves and the style.** When you record into a groove with **SEQ** and **REC**, Polly makes an edited
copy and plays it from then on, and the style itself doesn't change. The groove's pill then shows "(edited)", as in "Groove A (edited)". When you turn the Style knob, only
the grooves that still play the style change, so your edited copy stays. To give a groove back to the style, press
**SEL** on the Band page and choose BACK TO STYLE. You set mutes with **KNOB 4** on the Band page, and they
belong to the song. A muted instrument is muted in every groove, and muting never makes a copy.

**Your QY70 styles.** If you own a QY70, Polly can play its 128 preset styles. Polly builds them from your QY70's
main ROM, which MAME calls `qy70main.bin`. Nothing of Yamaha's comes with Polly. In the browser, press **Load QY70 ROM** on the
emulator's page, and the ROM stays in your browser. To put them on the FM-1, connect it with a USB cable and run
`python3 tools/qy70_install.py qy70main.bin`. The tool needs `pip3 install mido python-rtmidi`,
and the install takes about 30 seconds. The QY70 styles then follow Polly's 16 styles on the Style knob, whose label then reads "QY style".

## The controls

| Control | What it does |
|---|---|
| **PLAY** / **REC** | **PLAY** starts and stops. On the Song page, it plays the song from section 1. **REC** records what the keys play on this page. On Home it records a new progression. On Band and Sound it records the selected instrument or melody, and on Song the sections. |
| **SEL** | Shows the page as a list over the knobs. The list has the page's values and its actions, such as CLEAR PROGRESSION or BACK TO STYLE. |
| **HOME**, held | While you hold it, the screen shows the shortcuts. Press a white key 1–16 for a progression, or black key 1–5 for the Intro, Groove A, Groove B, a Fill or the Ending, from the next bar. Turn **SELECT** for the tempo, or **PRESETS** for the song. Press **REC** to undo and **PLAY** to redo. |
| **HOME** | Opens Home. **KNOB 1** is the style, **KNOB 2** the tempo, **KNOB 3** the transpose and **KNOB 4** the progression. With the progression on "follow", the band follows the chords you play. Press **HOME** again for the Song page, which lists the sections. Turn **SELECT** there for page 2, with each section's transpose and the song's Intro, Ending and At end. |
| **ARP** | Opens the Progression page, where you write chords by bar, beat, root and type. Page 2 has the length, beats, bass and name. |
| **SEQ** | Opens the Band page, which shows the groove's eight instruments. **KNOB 1** is the grid, **KNOB 2** and **KNOB 3** move the cursor by bar and beat, and **KNOB 4** mutes. Page 2 sets the groove's length, beats and name. Press **SEQ** again to edit notes. |
| **EDIT** | Opens the Sound page, with the sound, type and range. Page 2 has the high key and channel. A melody has one page with its sound, channel and velocity. |
| **LFO** | Opens the Mixer, with volume, pan and sends. Page 2 sets the tone with Bright and Reso. |
| **FX** | Opens Effects, with reverb and chorus. The page shows each instrument's sends. |
| **ENV** | Opens the Style page. It sets which style each groove plays, on two pages. **KNOB 4** is the song's style. |
| **GLO** | Opens Setup, with the clock, MIDI out, lights, click and QY70 styles. Page 2 shows the CPU load, voices and version. |
| **SAVE** | Saves. It's lit when something isn't saved, and Polly also saves by itself when it's stopped. On Home or the Progression page, hold it and press a white key to copy the progression there. On the Band page, it copies the groove. |
| **SELECT** / **ALGORITHM** | **SELECT** turns the page, or moves up and down in a list. **ALGORITHM** picks the instrument, from D1 to C4 and then the melodies M1 and M2. |
| **OCT−** / **OCT+** | Move the keys an octave. On Progression, they move the cursor. |

The dots over the knobs show which page of a button you're on. The line over the knobs shows where you are,
such as "S1 › Pop › Groove A › C1 Piano". Hold any button for a second to see what it does there. Each
colour means one thing. Teal is what sounds now, and coral is what you do. Slate and amber are Groove A and B,
plum is the melodies, and ink is everything else. MIDI in, over USB or TRS, plays all 16
channels. On the Setup page, you can let its clock drive the arranger.

## Building

```sh
./build.sh                                  # build/polly.fwsc (identity FM-1_300)
sh tests/run_tests.sh                       # host tests, the app in the simulator, the web build
python3 tools/fm1_install.py build/polly.fwsc --yes
web/emu/publish.sh                          # the emulator at charles.pizza/qy/ ([QY70_ROM=...] only for its checks)
```

The factory styles are text files in `styles/`, and `tools/make_styles.py` compiles them. `styles/README.md`
describes the format. Their drums are performances from Google Magenta's
[Groove MIDI Dataset](https://magenta.tensorflow.org/datasets/groove) (Gillick, Roberts, Engel, Eck,
Bamman; © Google LLC, CC BY 4.0), excerpted and quantised.

See LICENSING.md.
