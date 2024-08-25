<br />

<br />

Objective: Tag audio files with [Essentia](https://essentia.upf.edu/) and Python, on Windows, and use these genre and mood tags with Search-by-Distance-SMP and foobar2000.

It's also possible on Linux, with a few modifications.

This is an alternative to some of the tags provided by [AcousticBrainz](https://acousticbrainz.org/).

<br />

<br />

> [!NOTE]
> I can only write tags to `flac` and `mp3` files. I don't know how to do it with other file types.

<br />

<br />

**Does it work well with Search-by-Distance?**

It's good for moods. For genres, it's a little less good, with variable results.  
It also depends on the models, and the settings: maybe I give too much weight to moods in my Search-by-Distance settings.  
All in all, I'm very happy with it. With the Graph and carefully hand-crafted tags, it could be perfect. 👌

Before, I only took these tags from AcousticBrainz:

<details><summary>My old AcousticBrainz tags</summary>
<p>

```
AB genre Gtzan      : Jazz
AB genre Elec class : House
AB genre Dortmund   : Electronic
AB genre Rosamerica : Rhythm and Blues
AB bpm              : 162
AB key              : Am
AB mood             : Not acoustic; Not aggressive; Electronic; Not happy; Not party; Relaxed; Not sad
```

</p>
</details>

So for me, it's much more precise than before.  
In fact, this precision was already available in the high-level data from AcousticBrainz.  
But here we can choose the models, and the analysis can be done locally.

**Disadvantages:**

- It will take some time at the beginning if you want to understand the script, modify it, make tests.
- It will take time if you want to tag your entire library. It took me several weeks. It heats up the computer.
- I can only tag flac and mp3 files.  
  I have a few files of a different type. I converted them to flac, then manually copied the new tags in foobar to the original files. Then I deleted the flac copy.
- If there are different parts in the song, the scores will be an average over the song.

