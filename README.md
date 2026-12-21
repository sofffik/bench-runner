# ML weights and numerical data · benchmark runner

Benchmark jobs for model weights, whole numbers and channel relationships.

**[MLCodec results](https://github.com/sofffik/mlcodec/blob/main/docs/RESULTS.md)**

This repository runs measurement jobs through [GitHub Actions](https://github.com/sofffik/bench-runner/actions).
For software and installation instructions, use the project links below.

## Why the payload is encrypted

`payload.enc` holds the benchmark scripts and the codec build under test. It is encrypted with AES-256 and unpacked
inside the job from a repository secret, because the code it measures is not published yet while the method is still
being written up. The workflow in `.github/workflows/` is plain text: it unpacks the payload, runs it under a time
limit, and uploads the output as a build artifact. Nothing is sent anywhere else.

## Related projects

- **[ffmpeg-dcx](https://github.com/sofffik/ffmpeg-dcx)** — lossless video (dcxv), audio (dcxa) and 32-bit float depth (dcx), with measurements under `research/`
- **[mlcodec](https://github.com/sofffik/mlcodec)** — lossless compression for model weights, checkpoints, fine-tunes and GGUF repositories

Author: Sofia Budman ([sofffik](https://github.com/sofffik)).
