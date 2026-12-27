<!-- guide -->
# Eine Stimme für HomeDarts teilen

[English](README.md)

Der Caller von [HomeDarts for Autodarts](https://github.com/Dennis-Otto/homedarts-for-autodarts) sagt deine Darts in Home Assistant an. Mit dieser Vorlage teilst du eine Stimme für ihn, zum Beispiel deine eigene. Wem sie gefällt, der fügt eine einzige Adresse ein und hat sie.

**Alles geht im Browser.** Du installierst nichts und musst GitHub nicht kennen. Es dauert etwa zehn Minuten.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/images/steps.de.dark.svg">
  <img src=".github/images/steps.de.svg" alt="Vier Schritte: HomeDarts macht eine Datei aus deiner Stimme, nur mit ihren Ansagen. Du legst sie auf eine Seite, die dir bei GitHub gehört. GitHub sieht sie sich an, wie HomeDarts beim Laden. Andere fügen die Adresse ein, hören sie an und laden sie." width="100%">
</picture>

## 1. Hol die Datei aus HomeDarts

1. Öffne in Home Assistant die Einstellungen des Callers: oben rechts im Dashboard der Stift, dann **Ansicht Anzeigetafel**. Bei einer eigenen Karte öffnest du ihren Editor und dann **Caller-Optionen**.
2. Tippe unter **Stimme** neben deiner Stimme auf **Mehr** und dann auf **Diese Stimme teilen**.
3. Trage den Namen der Stimme ein und deinen eigenen. Den sehen alle, ein Spitzname genügt. Wähle dann, [was andere damit machen dürfen](#was-dürfen-andere-damit).
4. Tippe auf **Datei erstellen**. Dein Browser lädt sie herunter, etwa `homedarts-voice-lea.zip`. Lass sie, wie sie ist.

In die Datei kommt nur, was HomeDarts selbst ansagt. Die Namen deiner Spieler, deine Einlaufmusik und deine Schlüssel bleiben zu Hause.

## 2. Leg eine Seite für sie an

Du brauchst ein Konto bei [GitHub](https://github.com/signup), das nichts kostet. Die Seite, die du dort anlegst, heißt *Repository*. GitHub gibt es nur auf Englisch, die Wörter zum Anklicken stehen deshalb hier genauso.

1. Öffne **[ein neues Repository aus dieser Vorlage](https://github.com/new?template_owner=Dennis-Otto&template_name=homedarts-voice-template&name=homedarts-voice-lea&visibility=public)**.
2. Als Namen schreibst du `homedarts-voice-` und den Namen deiner Stimme. Lass es auf *Public*: Ein privates kann sonst niemand sehen.
3. Wähle **Create repository**. Diese Anleitung steht jetzt auf deiner eigenen Seite. Mach dort weiter, und wähle oben wieder *Deutsch*.

## 3. Leg die Datei hinein und veröffentliche sie

1. Öffne auf **deiner** Seite **[Create a new release](../../releases/new?tag=1)**. Ein *Release* ist eine Version, die andere laden können.
2. Steht neben *Tag* eine `1`? Wenn nicht, wähle es aus, tippe `1` und wähle **Create new tag**.
3. Zieh deine Datei auf **Attach binaries by dropping them here**, oder tippe dort und such sie aus. Warte, bis ihr Name erscheint.
4. Wähle **Publish release**.

GitHub sieht sich deine Stimme jetzt so an wie HomeDarts, wenn jemand sie lädt. **Komm nach zwei Minuten auf deine Seite zurück und lade sie neu:**

- **Die Anleitung ist weg, und die Seite deiner Stimme ist da?** Dann ist sie geteilt, mit Hörproben, ihrer Lizenz und ihrer Adresse.
- **Die Anleitung ist noch da?** Öffne [Actions](../../actions). Ein gelber Punkt heißt, dass es noch läuft. Ein rotes Kreuz heißt, dass mit der Datei etwas nicht stimmt: Wähle die Zeile, und du liest in einfachen Worten auf Englisch, was zu tun ist.

## 4. Probier sie aus und erzähl davon

Öffne in HomeDarts unter **Stimme** die **Stimmen von anderen**, füge die Adresse deiner Seite ein, etwa `https://github.com/lea/homedarts-voice-lea`, und tippe auf **Ansehen** und **Anhören**. Genau das tun alle, die deine Stimme haben wollen.

**Damit andere sie finden:** Wähle auf deiner Seite das Zahnrad neben *About*, schreib in einem Satz, wie deine Stimme klingt, und trage das Thema `homedarts-voice` ein. Dann steht sie in [der Liste aller Stimmen](https://github.com/topics/homedarts-voice).

**Du hast eine bessere Version?** Hol dir wie in Schritt 1 eine neue Datei und mach wie in Schritt 3 ein neues Release, mit dem Tag `2`.

## Was darf ich teilen?

| Deine Stimme | Was mitgeht |
| --- | --- |
| **Du hast sie selbst gesprochen** und die Dateien als MP3 oder WAV in ein [Voice-Pack](https://dennis-otto.github.io/homedarts-for-autodarts/scoreboard.de.html#voice-packs) gelegt | Die Aufnahmen |
| **Ein Freund hat sie gesprochen** und genau dazu Ja gesagt | Die Aufnahmen |
| **Eine freie Stimme von Piper** hat sie gesprochen | Die Aufnahmen, mit den Menschen hinter der Stimme. HomeDarts weiß, welche frei sind |
| **Eine andere Stimme einer Sprachausgabe,** etwa von Google, Home Assistant Cloud oder aus der Bibliothek von ElevenLabs | Nur das Rezept: welche Stimme es ist und wie sie ansagt. Jeder nimmt sie mit seinem eigenen Konto auf |

**Teile nie** die Stimme von jemandem, der nicht zugestimmt hat, von einem Kind, von einem bekannten Caller oder aus einem Film oder einer Sendung. Eine Stimme gehört dem Menschen, der sie spricht. Das gilt auch, wenn jemand sie nur nachmacht.

**Deine eigene Stimme, ganz ehrlich:** Mit diesen Aufnahmen kann jeder einer KI beibringen, wie du zu sprechen, und keine Lizenz verhindert das sicher. Was andere geladen haben, holst du auch nicht zurück. Teile sie nur, wenn du damit leben kannst.

### Und ElevenLabs?

HomeDarts legt nie Aufnahmen von ElevenLabs in die Datei, nur das Rezept. Was ElevenLabs spricht, darfst du nicht [zu freieren Bedingungen als deren eigenen](https://elevenlabs.io/use-policy) weitergeben, und eine Lizenz wie CC BY wäre freier.

| Bei ElevenLabs | Kann ich ihr Rezept teilen? |
| --- | --- |
| Eine Stimme der *Voice Library* | Ja. Wer sie aufnimmt, braucht dort ein bezahltes Abo |
| Eine, die du mit *Voice Design* gemacht hast | Nein. Niemand sonst hat sie |
| Der Klon einer Stimme | Nein. Niemand sonst hat ihn, und sein Name kann verraten, wer es ist |
| Eine *Default Voice* | Nein. ElevenLabs [schaltet sie](https://elevenlabs.io/docs/overview/capabilities/voices) am 31. Dezember 2026 ab |

**Mit einem kostenlosen Konto gibt es kaum etwas zu teilen,** denn damit geht die Bibliothek in Home Assistant nicht. Was du aufgenommen hast, spricht bei dir zu Hause weiter. Zeigst du es anderen, etwa in einem Video von eurem Abend, gilt beim kostenlosen Tarif zweierlei: Niemand darf damit Geld verdienen, und [`elevenlabs.io` muss im Titel stehen](https://elevenlabs.io/docs/help-center/legal/can-i-publish-the-content-i-generate-on-the-platform).

## Was dürfen andere damit?

Danach fragt dich HomeDarts bei eigenen Aufnahmen. Eine freie Stimme bringt ihre Lizenz mit.

| Du wählst | Andere dürfen | Gut für |
| --- | --- | --- |
| **CC BY** | Alles, wenn sie dich nennen | Die meisten. Nimm diese, wenn du unsicher bist |
| **CC0** | Alles, ohne ein Wort über dich | Du willst keinen Dank und so wenig Regeln wie möglich |
| **CC BY-SA** | Alles, wenn sie dich nennen und, was sie daraus machen, unter derselben Lizenz teilen | Was daraus entsteht, soll auch frei bleiben |
| **CC BY-NC** | Alles außer Geld verdienen, wenn sie dich nennen | Eine Kneipe, die Eintritt nimmt, oder ein Video mit Werbung soll dich vorher fragen |

Wer die Stimme schon hat, dem kannst du die Lizenz nicht mehr wegnehmen.

## Etwas klappt nicht?

- **Ein gelber Punkt.** Die Prüfung dauert etwa zwei Minuten. Dein Release ist währenddessen schon öffentlich.
- **Ein rotes Kreuz.** Das Release ist wieder ein Entwurf. Öffne [Releases](../../releases), wähle den Stift daneben, nimm die alte Datei heraus, zieh die richtige hinein und wähle noch einmal **Publish release**.
- **„HomeDarts can’t check a voice“.** An deiner Stimme liegt es nicht. Veröffentliche das Release morgen noch einmal.
- **Die Seite ändert sich nicht.** Öffne **Actions → Share my voice → Run workflow** und trage das Tag deines Releases ein, etwa `1`.
- **Du willst sie nicht mehr teilen.** Lösch die ganze Seite: **Settings**, und ganz unten **Delete this repository**. Wer die Stimme schon hat, behält sie.
- **Etwas anderes?** [Frag hier](https://github.com/Dennis-Otto/homedarts-voice-template/issues), gern auf Deutsch.

## Was hier drin ist

| Datei | |
| --- | --- |
| `README.md`, `README.de.md` | Diese Anleitung und später die Seite deiner Stimme. Schreib hinein, was du magst: Eine neue Version ändert nur die Liste der Stimmen |
| `voices/` | Kommt mit deinem ersten Release: was HomeDarts von deiner Stimme weiß, in `voice.json`, und ihre Hörproben |
| `.github/` | Die Prüfung und höchstens einmal im Monat ein Pull Request, der ihre Werkzeuge aktuell hält |

Eine Seite kann mehrere Stimmen haben: Gib jeder ein eigenes Release, etwa `lea-1` und `sam-1`, und zähle jede für sich: Die nächste Version der ersten ist `lea-2`. HomeDarts lädt dann von der Adresse der Seite die neueste und jede andere von der Adresse ihres Releases.

## Lizenz

Diese Vorlage steht unter [MIT-0](LICENSE): Nimm, was du magst, ohne ein Wort darüber. Das ist nicht die Lizenz deiner Stimme. Die steht auf ihrer Seite.
