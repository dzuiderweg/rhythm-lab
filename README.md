# Rhythm Lab

Rhythm Lab is a place to experiment. Drop in a loop or load a clip from LUNA, then press **Play**. A little randomness can turn a familiar sample into rhythms and melodies you might never have thought to play. Try it on that loop you’ve heard in a dozen tracks and make it your own.

Try moving one control while you listen. When a groove catches your ear, keep its timing and swap the slices, or add a hit on the downbeat to give each bar a little more structure. Save a **Snapshot** when you hear something you like, then keep experimenting.

![Rhythm Lab workspace with the source above the three rhythm editors](https://raw.githubusercontent.com/dzuiderweg/rhythm-lab/v0.70.69/images/overview.png)

The four sections let you shape how the slices sound, choose when they play, and add accents and repeats.

## Source

Source shows your loop and where each slice starts. As each slice plays, its groups light up above the waveform. Use the **Shape** pad to change how the hits feel and **Tail tone** to make their tails brighter or darker. Click the sliders icon for a closer look at the envelope and filter controls.

Like the melody or chords in a sample? Click **Create stems** in the top bar, mute the **Drums** lane, and build a new pattern from the parts you like.

![Source waveform with slice markers, group indicators and the Shape pad](https://raw.githubusercontent.com/dzuiderweg/rhythm-lab/v0.70.69/images/source.png)

**Try this.** While the loop plays, move the **Shape** dot toward **Short** and **Sharp**. Listen for the gaps opening up between hits.

## Slices

Slices is home to the Pattern Builder. Click the grid to generate a random pattern. Like the rhythm but want to try different sounds? Click **New slices** to swap the sounds while keeping the timing.

![Pattern Builder with a grid for generating rhythms and arrows at either end of the step row](https://raw.githubusercontent.com/dzuiderweg/rhythm-lab/v0.70.69/images/slices.png)

**Try this.** While the loop plays, click **←** or **→** at either end of the step row to shift the pattern one step earlier or later. Moving the sequence can affect the groove.

## Place hits

Give your pattern a steady pulse. Choose slices from the **Low**, **Mid**, **High**, or **Mixed** group and pick where they land on the grid. Depending on your loop, some groups may be empty.

![Place hits with placement, hit density and level controls for a group](https://raw.githubusercontent.com/dzuiderweg/rhythm-lab/v0.70.69-listing.3/images/place-hits.png)

**Try this.** Turn on **Low**, choose **Every main beat**, and raise **Hit density** to 100%. Count along and listen for a low hit on each beat.

## Rhythm FX

In **Repeat**, choose where on the grid a hit can trigger echoes. **Same slice** echoes the original hit. **Related slice** looks for a similar sound in your loop. For a different feel, **Answer** plays into the gaps and **Syncopate** adds accents leading into stronger beats. You can also use both together.

![Rhythm FX with the Repeat switch, beat positions, spacing and four repeat levels](https://raw.githubusercontent.com/dzuiderweg/rhythm-lab/v0.70.69/images/rhythm-fx.png)

**Try this.** Start with a medium to sparse pattern that has a hit on a weak sixteenth. Turn on **Rhythm FX**, choose **Repeat**, and select **Weak 16ths**. Set the four **Repeat levels** from left to right to **50%, 0%, 25%, and 100%**. Listen for the gap on the second repeat and the accent on the fourth. Switch **Repeat sound** between **Same slice** and **Related slice** to hear how the phrase changes.

New samples start with **Normalize** on. If your groove sounds quiet after shaping, click **Auto Gain** beside **Mix Gain**. It sets the level once for playback and your next send. You can check both under **Tools → Audio levels**. When you hear a groove you want to build on, choose **Send to LUNA**.

## Install

Open the `.lunaaddon` from the [latest release](https://github.com/dzuiderweg/rhythm-lab/releases/latest) in LUNA 3.1.2 or later. Testing has focused on macOS.

[Third-party notices](https://github.com/dzuiderweg/rhythm-lab/blob/main/THIRD-PARTY-NOTICES.txt)
