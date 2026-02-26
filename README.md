# avatar-animator

## Estructura inicial

```
avatar-animator/
  pyproject.toml
  README.md
  src/
    avatar_animator/
      domain/
        models.py
        visemes.py
        character_config.py
      application/
        build_timeline.py
        render.py
      infrastructure/
        aligners/
          base.py
          mfa_aligner.py
          whisperx_aligner.py
        renderers/
          sprite_renderer.py
        exporters/
          ffmpeg_exporter.py
      cli/
        main.py
  assets/
    characters/
      my_character/
        character.yml
        poses/
        mouths/
  tests/
```