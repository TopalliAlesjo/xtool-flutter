# xtool-flutter

[![Read in English](https://img.shields.io/badge/Read_in-English-2f6fed?style=for-the-badge)](README.md)

**Compila un'app Flutter per iOS su Windows e installala sul tuo iPhone: niente Mac, niente macchina virtuale macOS.**

xtool-flutter è un fork di [xtool](https://github.com/xtool-org/xtool) con in più una
procedura documentata che compila un'app Flutter in un IPA arm64 di release dentro WSL2,
la firma con un Apple ID gratuito e la installa via USB.

> **Stato: sperimentale.** Provato una volta dall'inizio alla fine: una vera app Flutter con otto
> plugin nativi è stata compilata su Windows 11 + WSL2, installata su un iPhone con
> iOS 27, aperta, con accesso eseguito e dati reali a schermo. Solo build di release, niente hot
> reload, niente caricamento sull'App Store. Leggi i [limiti](Documentation/Flutter/GUIDE.md#limits)
> prima di iniziare.

> La guida e gli altri documenti sono in inglese.

## Cosa ottieni

- IPA Flutter di **release** per iPhone e iPad fisici (arm64), compilato su Linux/WSL2.
- Firma e installazione con un **Apple ID gratuito** tramite `xtool install`.
- Plugin nativi compilati come pacchetti Swift; uno strumento adatta i plugin scritti solo in Objective-C.
- Un collegamento USB che funziona da WSL: il driver Windows di Apple, portato dentro WSL da un
  piccolo relay locale (USB/IP si blocca durante i caricamenti).

## Avvio rapido

La procedura completa, con tutti i comandi, è in
**[Documentation/Flutter/GUIDE.md](Documentation/Flutter/GUIDE.md)**. In breve:

```bash
# Windows: wsl --install -d Ubuntu-24.04, poi dentro Ubuntu:
git clone https://github.com/TopalliAlesjo/xtool-flutter.git ~/xtool-flutter-lab/xtool
cp ~/xtool-flutter-lab/xtool/flutter/scripts/env.sh.example ~/xtool-flutter-lab/env.sh
source ~/xtool-flutter-lab/env.sh            # dopo aver installato Swift (passo 2 della guida)

cd ~/xtool-flutter-lab/xtool
bash flutter/scripts/build-native-deps.sh    # libimobiledevice a versione fissata
swift build --configuration release --product xtool
xtool sdk install /mnt/c/Users/<you>/Downloads/Xcode_27.xip   # SDK iOS dallo Xcode.xip di Apple

# Flutter per Linux, stessa versione della tua app, poi il compilatore AOT per iOS (una volta):
git clone --branch 3.47.5 --depth 1 https://github.com/flutter/flutter.git ~/xtool-flutter-lab/toolchains/flutter
bash flutter/scripts/prepare-flutter-ios.sh

# Compila:
cd ~/xtool-flutter-lab/apps/my_app && flutter pub get
APP_DISPLAY_NAME="My App" bash ~/xtool-flutter-lab/xtool/flutter/scripts/build-ipa.sh .

# Installa (Apple Mobile Device Support su Windows + relay attivo, vedi passo 8 della guida):
export USBMUXD_SOCKET_ADDRESS="UNIX:$HOME/xtool-flutter-lab/runtime/windows-usbmuxd.sock"
xtool auth login --mode password
xtool install --usb build/ios-linux/Runner.ipa
```

Poi sul telefono: attiva la **Modalità sviluppatore**, autorizza il tuo certificato **Apple Development**
in *Impostazioni → Generali → VPN e gestione dispositivi* e apri l'app.

## Requisiti

Windows 10/11 x64 con WSL2 · circa 60 GB liberi su disco · Apple ID gratuito (meglio uno
secondario) · iPhone/iPad + cavo USB · Node.js e 7-Zip su Windows · `.xip` di Xcode
scaricato da Apple (usato solo per ricavarne l'SDK iOS).

## Documentazione

| Documento | Contenuto |
| --- | --- |
| [GUIDE.md](Documentation/Flutter/GUIDE.md) | Preparazione da zero, compilazione, installazione, uso quotidiano, limiti, sicurezza, versioni provate |
| [TROUBLESHOOTING.md](Documentation/Flutter/TROUBLESHOOTING.md) | Ogni errore incontrato finora e la sua soluzione |
| [TOOLING-TESTS.md](Documentation/Flutter/TOOLING-TESTS.md) | Controlli di regressione, correzioni di robustezza della CLI, relay USB privato e manutenzione |
| [flutter/](flutter) | Script: dipendenze native, preparazione degli strumenti iOS, build dell'IPA, adattatore dei plugin, relay USB per Windows |

## Come funziona

Il compilatore AOT di Flutter per iOS (`gen_snapshot`) viene ricompilato per Linux dalla revisione di
Dart fissata dal tuo Flutter; Runner e i plugin vengono compilati con SwiftPM usando
l'SDK iOS che `xtool sdk` estrae da Xcode.xip; icone e storyboard passano
da reimplementazioni per Linux di `actool`/`ibtool`; `xtool` prepara i profili, firma e
installa. I dettagli sono nella [guida](Documentation/Flutter/GUIDE.md#how-it-works).

## Riconoscimenti e licenza

- [xtool](https://github.com/xtool-org/xtool) di Kabir Oberai — MIT. Questo fork segue le
  release del progetto originale e include [correzioni mirate di robustezza della CLI](Documentation/Flutter/TOOLING-TESTS.md).
- [omarchy-apple-dev](https://github.com/joshuaswarren/omarchy-apple-dev) di Joshua
  Warren — MIT. La sua compilazione di Flutter su Linux (`gen_snapshot` per Linux, pacchetto
  SwiftPM di base, `actool`/`ibtool`) è il cuore della build dell'IPA; viene scaricata a un
  commit fissato e modificata, non inclusa nel repository.
- [libimobiledevice](https://libimobiledevice.org) — LGPL-2.1, compilata dai sorgenti, non ridistribuita.

Questo repository ha licenza MIT ([LICENSE.md](LICENSE.md)). Non è affiliato ad
Apple, Google o al team di Flutter. Si basa su API private di Apple per i servizi agli
sviluppatori: usalo con i tuoi dispositivi e account, nel rispetto dei termini di Apple.

---

# xtool (progetto originale)

Sostituto multipiattaforma di Xcode. Compila e distribuisci app iOS con SwiftPM su Linux, Windows e macOS.

## Panoramica

xtool è uno strumento multipiattaforma (Linux/WSL/macOS) che replica le funzioni di Xcode con standard aperti.

✅ Trasforma un pacchetto SwiftPM in un'app iOS

✅ Firma e installa app iOS

✅ Usa gli Apple Developer Services da codice

## Per iniziare

1. Segui la guida per installare `xtool`
    - [Installazione (Linux/Windows)](https://xtool.sh/documentation/xtooldocs/installation-linux)
    - [Installazione (macOS)](https://xtool.sh/documentation/xtooldocs/installation-macos)
2. Crea ed esegui la tua prima app con xtool seguendo il [tutorial](https://xtool.sh/tutorials/xtooldocs/first-app)!

## Esempi

### Schermata

![Schermata di xtool avviato da VSCode](Documentation/xtool.docc/Resources/Cover.png)

### Riga di comando

```bash
$ xtool --help
OVERVIEW: Cross-platform Xcode replacement

USAGE: xtool <subcommand>

OPTIONS:
  -h, --help              Show help information.

CONFIGURATION SUBCOMMANDS:
  setup                   Set up xtool for iOS development
  auth                    Manage Apple Developer Services authentication
  sdk                     Manage the Darwin Swift SDK

DEVELOPMENT SUBCOMMANDS:
  new                     Create a new xtool SwiftPM project
  dev                     Build and run an xtool SwiftPM project
  ds                      Interact with Apple Developer Services

DEVICE SUBCOMMANDS:
  devices                 List devices
  install                 Install an ipa file to your device
  uninstall               Uninstall an installed app
  launch                  Launch an installed app

  See 'xtool help <subcommand>' for detailed help.
```

### Libreria

xtool include una libreria per usare dalla tua app gli Apple Developer Services, i dispositivi iOS e altro. Per usarla, aggiungi `XKit` come dipendenza SwiftPM.

```swift
// dipendenza del pacchetto:
.package(url: "https://github.com/xtool-org/xtool", .upToNextMinor(from: "1.2.0"))
// dipendenza del target:
.product(name: "XKit", package: "xtool")
```
