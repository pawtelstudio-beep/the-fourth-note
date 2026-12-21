# The Fourth Note · Playback files

[Watch the film and play the score](https://pawtelstudio.github.io/the-fourth-note/) · [Project notes](../README.md)

The site serves a single 56-second, 1920 × 1080 MP4. The six parts here are consecutive byte ranges of that file. They cannot be played separately. To reconstruct a local copy, run this from this folder with Python 3.

```sh
python -c "from pathlib import Path; Path('The-Fourth-Note-v05.mp4').write_bytes(b''.join(Path(f'film.part{i:02d}').read_bytes() for i in range(1,7)))"
```

The [publishing workflow](../.github/workflows/publish.yml) checks the assembled file against the original SHA-256 before deployment.

`1dde1aa33d2c3e483f999b806d61d83a11b05c3a26c2019efa355eacb4ad9f85`

The first three pearls play `one.wav`, `two.wav` and `three.wav`. The fourth switches between `mother.wav` and `calf.wav`. The player loads them from `notes/` on the published site.

© 2026 Agnieszka Pawtel / Pawtel Studio. All rights reserved.
