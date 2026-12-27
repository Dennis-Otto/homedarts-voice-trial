<!-- guide -->
# Share a voice for HomeDarts

[Deutsch](README.de.md)

The caller of [HomeDarts for Autodarts](https://github.com/Dennis-Otto/homedarts-for-autodarts) calls your darts in Home Assistant. With this template, you share a voice for it, such as your own. Whoever likes it pastes one address and has it.

**Everything works in your browser.** There is nothing to install, and you don't have to know GitHub. It takes about ten minutes.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/images/steps.dark.svg">
  <img src=".github/images/steps.svg" alt="Four steps: HomeDarts makes a file of your voice, with its calls only. You drop it into a page of your own on GitHub. GitHub looks at it as HomeDarts does on loading. Others paste the address, listen, and load it." width="100%">
</picture>

## 1. Get the file from HomeDarts

1. In Home Assistant, open the settings of the caller: the pencil at the top right of the dashboard, then **Scoreboard view**. For a card of your own, open its editor, then **Caller options**.
2. Under **Voice**, tap **More** beside your voice, then **Share this voice**.
3. Fill in the name of the voice and your name, which everybody sees: a nickname is enough. Then choose [what others may do with it](#what-may-others-do-with-it).
4. Tap **Make the file**. Your browser downloads it, such as `homedarts-voice-lea.zip`. Leave it as it is.

Only what HomeDarts itself calls gets into the file. The names of your players, your walk-on songs and your keys stay at home.

## 2. Make a page for it

You need an account on [GitHub](https://github.com/signup), which costs nothing. The page that you make there is called a *repository*.

1. Open **[a new repository from this template](https://github.com/new?template_owner=Dennis-Otto&template_name=homedarts-voice-template&name=homedarts-voice-lea&visibility=public)**.
2. Write `homedarts-voice-` and the name of your voice as its name. Leave it *Public*: nobody else can see a private one.
3. Select **Create repository**. This guide is now on your own page. Go on there.

## 3. Put the file in, and publish it

1. On **your** page, open **[Create a new release](../../releases/new?tag=1)**. A *release* is a version that people can load.
2. Is there `1` beside *Tag*? If not, select it, type `1`, and select **Create new tag**.
3. Drop your file onto **Attach binaries by dropping them here**, or tap there and choose it. Wait until its name appears.
4. Select **Publish release**.

GitHub now looks at your voice as HomeDarts does when somebody loads it. **Come back to your page after two minutes and load it again:**

- **This guide is gone, and the page of your voice is there?** Then it is shared, with samples, its licence and its address.
- **The guide is still there?** Open [Actions](../../actions). A yellow dot means that it still works. A red cross means that something is wrong with the file: select the line, and you read in plain words what to do.

## 4. Try it, and tell others

In HomeDarts, open **Voices from others** under **Voice**, paste the address of your page, such as `https://github.com/lea/homedarts-voice-lea`, and tap **Look at it** and **Listen**. That is what everybody does who wants your voice.

**Let others find it:** on your page, select the wheel beside *About*, write in a sentence what your voice sounds like, and add the topic `homedarts-voice`. Then it is in [the list of all voices](https://github.com/topics/homedarts-voice).

**You have a better version?** Get a new file as in step 1, and make a new release as in step 3, with the tag `2`.

## What may I share?

| Your voice | What goes with it |
| --- | --- |
| **You have spoken it yourself,** and put the files into a [voice pack](https://dennis-otto.github.io/homedarts-for-autodarts/scoreboard.html#voice-packs) as MP3 or WAV | The sounds |
| **A friend has spoken it,** and has said yes to exactly this | The sounds |
| **A free voice of Piper** has spoken it | The sounds, with the people behind the voice. HomeDarts knows which ones are free |
| **Another voice of an engine,** such as Google, Home Assistant Cloud or the library of ElevenLabs | The recipe alone: which voice it is, and how it calls. Everybody records it with an account of their own |

**Never** share the voice of somebody who hasn't agreed, of a child, of a known caller, or from a film or a show. A voice belongs to whoever speaks it. That goes for an imitation as well.

**Your own voice, honestly:** from these recordings, anybody can teach an AI to speak like you, and no licence surely prevents that. What people have loaded, you can't take back either. Share it only if you can live with that.

### What about ElevenLabs?

HomeDarts never puts sounds of ElevenLabs into the file, only the recipe. What ElevenLabs says, you may not pass on [on freer terms than its own](https://elevenlabs.io/use-policy), and a licence such as CC BY would be freer.

| At ElevenLabs | Can I share its recipe? |
| --- | --- |
| A voice of the *Voice Library* | Yes. Whoever records it needs a paid plan there |
| One that you have made with *Voice Design* | No. Nobody else has it |
| A clone of a voice | No. Nobody else has it, and its name may say who it is |
| A *default voice* | No. ElevenLabs [switches them off](https://elevenlabs.io/docs/overview/capabilities/voices) on December 31, 2026 |

**With a free account, there is hardly anything to share,** as it can't use the library in Home Assistant. What you have recorded goes on speaking at your home. If you show it to others, such as in a video of your evening, two things hold for the free plan: nobody may earn money with it, and [`elevenlabs.io` has to be in the title](https://elevenlabs.io/docs/help-center/legal/can-i-publish-the-content-i-generate-on-the-platform).

## What may others do with it?

HomeDarts asks you that for sounds of your own. A free voice brings its licence along.

| You choose | Others may | Good for |
| --- | --- | --- |
| **CC BY** | Everything, if they name you | Most people. Choose this one if you aren't sure |
| **CC0** | Everything, without a word about you | You want no thanks, and as few rules as possible |
| **CC BY-SA** | Everything, if they name you and share what they make of it under the same licence | What comes of it should stay free as well |
| **CC BY-NC** | Everything but earn money, if they name you | A bar that charges for the evening, or a video with advertising, had better ask you first |

You can't take a licence back from those who have the voice already.

## Something is wrong?

- **A yellow dot.** The check takes about two minutes. Your release is public already while it runs.
- **A red cross.** The release is a draft again. Open [Releases](../../releases), select the pencil beside it, remove the old file, drop the right one there, and select **Publish release** again.
- **"HomeDarts can't check a voice".** Nothing is wrong with yours. Publish the release again tomorrow.
- **The page doesn't change.** Open **Actions → Share my voice → Run workflow**, and enter the tag of your release, such as `1`.
- **You don't want to share it any more.** Delete the whole page: **Settings**, and at the very bottom **Delete this repository**. Whoever has the voice already keeps it.
- **Something else?** [Ask here](https://github.com/Dennis-Otto/homedarts-voice-template/issues).

## What is in here

| File | |
| --- | --- |
| `README.md`, `README.de.md` | This guide, and later the page of your voice. Write into it whatever you like: a new version only changes the list of the voices |
| `voices/` | Comes with your first release: what HomeDarts knows of your voice, in `voice.json`, and its samples |
| `.github/` | The check, and once a month at most a pull request that keeps its tools current |

One page can have several voices: give each a release of its own, such as `lea-1` and `sam-1`, and count each on its own: the next version of the first is `lea-2`. HomeDarts then loads the newest one from the address of the page, and each of the others from the address of its release.

## Licence

This template is [MIT-0](LICENSE): take what you like, without a word about it. That isn't the licence of your voice, which is on its page.
