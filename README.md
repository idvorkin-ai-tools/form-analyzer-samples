# Form Analyzer Samples

Sample videos for [FormAnalyzer](https://github.com/idvorkin/swing-analyzer) exercise analysis.

## Structure

```
exercises/
├── kettlebell-swing/
│   ├── good/     # Examples of proper form
│   └── bad/      # Examples of form issues
├── pull-up/
│   ├── good/
│   └── bad/
├── bulgarian-split-squat/
│   └── good/
└── pistols/      # Pistol squats (listed as "pistol-squat" in index.json)
```

## Usage

Videos can be fetched directly from GitHub raw URLs:

```
https://raw.githubusercontent.com/idvorkin-ai-tools/form-analyzer-samples/main/exercises/kettlebell-swing/good/swing-sample.webm
```

Or use the `index.json` manifest to discover available samples programmatically: each entry's `path` is relative to `baseUrl`.

## Contributing

To add new samples:
1. Place video in appropriate `exercises/<type>/good/` or `exercises/<type>/bad/` folder
2. Strip its metadata. Phone videos carry the place, the time and the phone model, and this repo is public:
   `ffmpeg -i in.webm -map 0 -map_metadata -1 -map_metadata:s -1 -c copy out.webm`, then check with
   `ffprobe -show_entries format_tags:stream_tags out.webm`
3. Make the pose track (if any) from the stripped file: its `sourceVideoHash` must match the video's bytes
4. Update `index.json` manifest
5. Create PR
