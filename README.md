# 👋 Hi, I’m @himansu73

## [H73 Studio](https://github.com/himansu73/soundcraft2.o)

My independent edition of SoundCraft supports creating 256 tracks at once and exporting mixes or stems up to 12 hours long, subject to file format limits.

[My fork](https://github.com/himansu73/soundcraft2.o) · [Original project](https://github.com/storytold/soundcraft)

SoundCraft is an open-source digital audio workstation built in Rust by [storytold](https://github.com/storytold) and contributors.

What happens when you press Play?

1. The [player](https://github.com/himansu73/soundcraft2.o/blob/main/crates/playback/src/lib.rs) gives the audio callback a snapshot of the session. When you edit a track, the interface swaps in a new snapshot without making playback wait.
2. The [mix engine](https://github.com/himansu73/soundcraft2.o/blob/main/crates/mix/src/lib.rs) processes audio one block at a time. It applies clip fades, effects, volume and pan before routing the sound to the outputs.
3. Exporting a mix uses the same processing code as live playback, so the same fades and automation carry over to the exported file.

## Exploring [FigCraft](https://github.com/himansu73/figcraft2.o)

[My fork](https://github.com/himansu73/figcraft2.o) · [Original project](https://github.com/storytold/figcraft)

FigCraft is an open-source interface design and prototyping tool built in Rust by [storytold](https://github.com/storytold) and contributors.

What happens when you resize a frame?

1. The [document model](https://github.com/himansu73/figcraft2.o/blob/main/crates/doc/src/lib.rs) stores frames and shapes in a tree. Undo snapshots share unchanged nodes, so an edit only needs to copy the nodes it touches.
2. The [layout engine](https://github.com/himansu73/figcraft2.o/blob/main/crates/layout/src/lib.rs) recalculates how much room each child gets. A fixed button keeps its width while a neighboring Fill field can take the remaining space.
3. The [renderer](https://github.com/himansu73/figcraft2.o/blob/main/crates/render/src/lib.rs) uses tiny-skia to draw the visible region on the CPU, with the same rendering code on desktop and web.

<!---
- 👀 I’m interested in ...
- 🌱 I’m currently learning ...
- 💞️ I’m looking to collaborate on ...
- 📫 How to reach me ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...


himansu73/himansu73 is a ✨ special ✨ repository because its `README.md` (this file) appears on your GitHub profile.
You can click the Preview link to take a look at your changes.
--->
