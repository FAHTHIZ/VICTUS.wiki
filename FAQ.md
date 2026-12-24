# FAQ

### Is Gamut ready for my game?

Probably not yet, unless you enjoy being early. No game has shipped on it, there are no prebuilt
downloads, and it has not run on a physical phone or consumer GPU. The
[Known limitations](https://github.com/FAHTHIZ/gamut/blob/main/docs/KNOWN_LIMITATIONS.md) page labels every subsystem honestly.

### Why is the first build so slow?

It compiles the engine, Studio, the tests, the samples and every dependency from source. Later
builds are incremental. [Building](https://github.com/FAHTHIZ/gamut/blob/main/docs/BUILDING.md) has the measurements.

### Do I need to write code?

No. The No-Code templates are built entirely from Behaviours, and you can add Luau or visual
graphs later without throwing anything away. See [[Scripting]].

### Which platforms work?

Linux, Windows and macOS build in CI. Android APKs are packaged in CI and Web export is
experimental. The details, including what has really run versus only built, are in
[Platform support](https://github.com/FAHTHIZ/gamut/blob/main/docs/PLATFORM_SUPPORT.md).

### What license is it under?

Apache-2.0 for the engine. The first-party asset library is CC0, so you can use it in anything,
sold or free.

### I am coming from Unity or Unreal. Where is everything?

The README has a mapping table for both, and
[Unreal editor parity](https://github.com/FAHTHIZ/gamut/blob/main/docs/UNREAL_EDITOR_PARITY.md) goes feature by feature.

### Where do I ask something that is not here?

[Discussions](https://github.com/FAHTHIZ/gamut/discussions) for questions and show-and-tell,
[Issues](https://github.com/FAHTHIZ/gamut/issues) for bugs.
