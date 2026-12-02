# Song Comprehension: Technical Exploration Notes

This project explores how to turn song recordings into chord charts that musicians can use. The four sections record the tools evaluated, the processing steps tested, and the limitations observed. The comparisons are qualitative and reflect the recordings and configurations used in these experiments.

## 1. Rhythm analysis

| Detector | Observations |
| --- | --- |
| [Beat Transformer](https://github.com/zhaojw1998/Beat-Transformer) | Best overall in the Chord Mini tests. Handled the seven- and eleven-beat patterns tested, but occasionally missed beats or downbeats. |
| [Beat This!](https://github.com/CPJKU/beat_this) | Ran faster than Beat Transformer. Beat-interval plots helped inspect its output. Accuracy was lower, especially on the seven- and eleven-beat patterns. |
| [madmom](https://github.com/CPJKU/madmom) | Simplest of the tested options. Performed below Beat This! in this comparison. |

**Post-processing tested.** Interpolated missing beats and downbeats in the Beat Transformer output to fill gaps in the song's beat grid.

**Open issue.** A single five-beat bar in an otherwise four-beat passage can cause the detector to misplace the next downbeat. Identifying the correct bar start in this case requires interpreting the surrounding musical context.

## 2. Chord progression analysis

[Chord Mini](https://github.com/ptnghia-j/ChordMiniApp)'s **[Chord CNN–LSTM](https://github.com/ptnghia-j/chord-cnn-lstm-model)** is the best open-source model evaluated so far for chord recognition in this project. It represents chords using a root and triad quality, a bass note, and separate components for the seventh, ninth, eleventh, and thirteenth. This makes it easy to compare chords that share a base structure and differ in their extensions.

Triads and seventh chords were generally reliable in the tests. Predictions for higher extensions sometimes sounded implausible in the context of the progression. The component representation also leaves harmonic similarity within a key unmodeled. A separate experiment used a customized **voice-leading distance** to explore that gap, combining movement between chord tones with penalties based on the harmonic context.

## 3. Lyric processing and alignment

The workflow searches **[LRCLIB](https://lrclib.net/docs)** by song title and artist and selects a synced lyric result. Its line-level timestamps provide the starting points for estimating character or word boundaries from audio.

| Method | Approach and observations |
| --- | --- |
| [STARS](https://github.com/BurAndBY/STARS) | Used detected syllable starts and ends to estimate when individual Chinese characters were sung. This Chinese-specific workflow ran faster than either forced aligner. |
| [Montreal Forced Aligner (MFA)](https://github.com/MontrealCorpusTools/Montreal-Forced-Aligner) | Used the known lyrics and corresponding audio to estimate finer boundaries. Its timestamps appeared less accurate than Qwen's in the examples compared. |
| [Qwen3 ForcedAligner](https://huggingface.co/Qwen/Qwen3-ForcedAligner-0.6B) | Tested forced alignment for Chinese characters and English words. It produced better timestamps than MFA in the comparison. |

Both forced aligners could produce unreliable boundaries when the sung words were difficult to make out.

## 4. Melody transcription

**[Muscriptor](https://github.com/muscriptor/muscriptor)** produced the best vocal melody transcription among the methods evaluated. The initial experiment ran it directly on a vocal stem. A follow-up experiment separated lead and harmony candidates before transcribing and selecting the melody.

1. **Isolate the vocals.** Extract a vocal stem from the recording with [Demucs](https://github.com/facebookresearch/demucs).
2. **Separate lead and harmony.** Run three rounds of separation in the [MedleyVox](https://github.com/jeonchangbin49/MedleyVox) setup to produce up to eight vocal candidates. In windows of about one second or less, retain the two loudest candidates and stitch them across windows to approximate the lead vocal and strongest harmony.
3. **Transcribe and select the melody.** Transcribe the retained vocals with Muscriptor, then use [MIDI Melody Identification](https://github.com/lucainiaoge/midi-melody-identification) to select the main melody track from the resulting MIDI.

The additional processing made a modest improvement and recovered the main line in some passages. Imperfect vocal separation and pitches between semitones still led to incorrect notes. The transcription required manual correction to fit a playable pitch and rhythm grid.

## References

### Rhythm analysis

- [Beat Transformer repository](https://github.com/zhaojw1998/Beat-Transformer)
- [Beat Transformer paper](https://arxiv.org/abs/2209.07140)
- [Beat This! repository](https://github.com/CPJKU/beat_this)
- [madmom repository](https://github.com/CPJKU/madmom)

### Chord progression analysis

- [Chord Mini repository](https://github.com/ptnghia-j/ChordMiniApp)
- [Chord CNN–LSTM repository used by Chord Mini](https://github.com/ptnghia-j/chord-cnn-lstm-model)
- [Original chord recognition implementation](https://github.com/music-x-lab/ISMIR2019-Large-Vocabulary-Chord-Recognition)
- [Large-Vocabulary Chord Transcription via Chord Structure Decomposition](https://archives.ismir.net/ismir2019/paper/000078.pdf)

### Lyric processing and alignment

- [LRCLIB API documentation](https://lrclib.net/docs)
- [STARS repository](https://github.com/BurAndBY/STARS)
- [Montreal Forced Aligner repository](https://github.com/MontrealCorpusTools/Montreal-Forced-Aligner)
- [Qwen3 ForcedAligner model repository](https://huggingface.co/Qwen/Qwen3-ForcedAligner-0.6B)

### Melody transcription

- [Muscriptor repository](https://github.com/muscriptor/muscriptor)
- [Demucs repository](https://github.com/facebookresearch/demucs)
- [MedleyVox repository](https://github.com/jeonchangbin49/MedleyVox)
- [MIDI Melody Identification repository](https://github.com/lucainiaoge/midi-melody-identification)
