# Pigeonhole

A mail app for the Mac that brings the inboxes of all your accounts together and helps you sort them with the keyboard. Made as a private project. / Eine Mail-App für den Mac, die alle Postfächer zusammenbringt und dir hilft, sie mit der Tastatur zu sortieren. Ein privates Projekt.

![Pigeonhole with invented mail](picture.png)

**[Download Pigeonhole.zip](https://github.com/VicoSeemann/pigeonhole/releases/latest/download/Pigeonhole.zip)** · [Deutsch](#deutsch) · [English](#english)

## Deutsch

### Installieren

Du brauchst einen Mac mit macOS 13 oder neuer und etwa 400 MB Platz.

1. **[Pigeonhole.zip herunterladen](https://github.com/VicoSeemann/pigeonhole/releases/latest/download/Pigeonhole.zip)** und mit einem Doppelklick entpacken.
2. Im Ordner „Pigeonhole“ doppelt auf **Install Pigeonhole.command** klicken. macOS blockiert die Datei beim ersten Mal, weil sie nicht aus dem App Store kommt. Klicke auf **Fertig**, nicht auf „In den Papierkorb legen“.
3. **Systemeinstellungen > Datenschutz & Sicherheit** öffnen, nach unten scrollen und neben „Install Pigeonhole.command“ auf **Dennoch öffnen** klicken und es noch einmal bestätigen. Dein Mac fragt nach deinem Passwort. Der Knopf ist etwa eine Stunde lang da; danach Schritt 2 wiederholen.
4. Ein Terminal-Fenster öffnet sich, lädt einmalig etwa 110 MB und baut die App. Wenn gefragt wird, ob Terminal auf „Downloads“ zugreifen darf, erlaube es. Am Ende öffnet sich Pigeonhole von selbst.

Den heruntergeladenen Ordner kannst du danach löschen. Pigeonhole liegt in „Programme“.

### Konto hinzufügen

| Konto | Passwort |
|---|---|
| Gmail | Ein App-Passwort von https://myaccount.google.com/apppasswords. Dafür muss die Bestätigung in zwei Schritten eingeschaltet sein. |
| iCloud | Ein app-spezifisches Passwort von https://account.apple.com, unter „Anmeldung und Sicherheit“. |
| IONOS, GMX, WEB.DE und andere | Das Passwort des Postfachs. Bei manchen Anbietern musst du IMAP zuerst in den Einstellungen erlauben. |
| Uni | Meistens dasselbe wie im Webmail. |

### Gut zu wissen

- Pigeonhole startet mit **Rehearsal**: Du kannst alles ausprobieren, und beim Sortieren wird auf deinen Mailservern nichts verschoben, bis du unten auf **Live** umschaltest. Senden, Sterne und „gelesen“ wirken sofort.
- Deine Mails und Passwörter bleiben auf deinem Mac. Passwörter sind mit dem Schlüsselbund verschlüsselt. Es gibt keinen Server dazwischen, und der Entwickler sieht nichts davon.
- Taste `?` zeigt alle Kurzbefehle.
- **Updates** kommen in der App: Wenn es eine neue Version gibt, steht in der Seitenleiste ein Knopf „Update to …“. Du kannst auch selbst nachsehen: Menü Pigeonhole > Check for Updates.
- **Entfernen:** Pigeonhole aus „Programme“ löschen. Im Finder mit ⇧⌘G zu `~/Library/Application Support` gehen und dort „Pigeonhole“ und „Pigeonhole App“ löschen. Deine Mails auf den Servern bleiben.

## English

### Install

You need a Mac with macOS 13 or newer and about 400 MB of space.

1. **[Download Pigeonhole.zip](https://github.com/VicoSeemann/pigeonhole/releases/latest/download/Pigeonhole.zip)** and double-click it to unpack it.
2. In the folder "Pigeonhole", double-click **Install Pigeonhole.command**. macOS blocks it the first time because it does not come from the App Store. Click **Done**, not "Move to Trash".
3. Open **System Settings > Privacy & Security**, scroll down and click **Open Anyway** next to "Install Pigeonhole.command", then confirm once more. Your Mac asks for your password. The button stays for about an hour; after that, repeat step 2.
4. A Terminal window opens, loads about 110 MB once and builds the app. If you are asked whether Terminal may use your Downloads folder, allow it. At the end Pigeonhole opens by itself.

You can delete the downloaded folder afterwards. Pigeonhole is in Applications.

### Add an account

| Account | Password |
|---|---|
| Gmail | An app password from https://myaccount.google.com/apppasswords. 2-Step Verification has to be on. |
| iCloud | An app-specific password from https://account.apple.com, under Sign-In and Security. |
| IONOS, GMX, WEB.DE and others | The password of the mailbox. Some providers want you to allow IMAP in their settings first. |
| University | Usually the same as in the webmail. |

### Good to know

- Pigeonhole starts in **Rehearsal**: you can try everything, and sorting moves nothing on your mail servers until you switch to **Live** at the bottom. Sending, stars and "read" take effect right away.
- Your mail and passwords stay on your Mac. Passwords are encrypted with the keychain. There is no server in between, and the developer sees none of it.
- Press `?` for all shortcuts.
- **Updates** arrive in the app: when there is a new version, the sidebar shows a button "Update to …". You can also look yourself: menu Pigeonhole > Check for Updates.
- **Remove it:** delete Pigeonhole from Applications. In the Finder, press ⇧⌘G, go to `~/Library/Application Support` and delete "Pigeonhole" and "Pigeonhole App". Your mail on the servers stays.
