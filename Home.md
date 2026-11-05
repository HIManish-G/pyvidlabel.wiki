# vidlabel wiki

An open, directory-based format and Python library for **video annotation data**: time markers and spans, bounding boxes, masks,
tracks and labels in one annotation table, with views for crops, releases you can pin, and loaders for training. It sits between your
labelling tools and your training code.

> **Status:** version 0.6.0, pre-release; "vidlabel" is a working name and nothing is published to PyPI yet. The test suite passes on
> Linux; Windows and macOS are not yet verified ([limitations](Limitations-and-Roadmap)).

## The idea in one minute

- **One annotation table.** A marker ("the ball is hit here"), a box, a mask and a track are rows with the same columns. *Who made a row*
  (a person, a model, an imported file) is a column, not a separate format.
- **Video pixels are never stored.** A dataset records where each video is and a hash of the file; annotations refer to its frames.
- **Plain files.** A folder of JSON and Parquet. No server, no database; share it by copying the folder.
- **Built for training.** `vidlabel build` compiles a sorted, hashed release you can pin; loaders turn it into frames with targets.
- **Crops are first-class.** Each region or time window a pipeline looks at is a *view*; annotations always live in full-frame coordinates.

## Find your way

| I want to... | go to |
|---|---|
| install it | [Installation](Installation) |
| make my first dataset in ten minutes | [Getting started](Getting-Started) |
| understand the model (columns, coordinates, tracks, status) | [Concepts](Concepts), [Glossary](Glossary) |
| follow a complete example | [Animal tracking](Tutorial-Animal-Tracking), [Satellite tiles](Tutorial-Satellite-Tiles) |
| do a specific task | [How-to recipes](How-To-Recipes) |
| handle several crops or time windows of one video | [Views](Views) |
| store masks | [Masks](Masks) |
| fix a validation error | [Validation](Validation) |
| pin the data a run used | [Releases](Releases) |
| train with PyTorch, and read video fast | [Training](Training), [Performance](Performance) |
| bring in annotations from another tool | [Writing a converter](Writing-a-Converter) |
| look up a command or function | [Command line](Command-Line-Reference), [Python API](Python-API-Reference) |
| read the exact format | [Specification](File-Format-Specification) |
| know why it is built this way | [Design decisions](Design-Decisions), [Architecture](Architecture) |
| check what works, what is unverified | [Limitations and roadmap](Limitations-and-Roadmap), [Compatibility](Compatibility-and-Versioning) |
| share a dataset safely | [Security](Security) |
| fix a problem | [Troubleshooting and FAQ](Troubleshooting-and-FAQ) |
| change vidlabel | [Development](Development), [Changelog](Changelog) |

## What a dataset looks like

```
my_dataset/
  manifest.json                 videos, views, spec version
  vocab.json                    the one shared label list
  videos/<video_id>/
    metadata.json               fps, frame count, size, rotation, content hash, where the file has been seen
    annotations.parquet         every annotation for this video
    frame_index.json            optional: per-frame timestamps and keyframes, for fast and exact seeking
  views/<view_id>.json          a crop / time ranges of a video
  compiled/<release_id>/        sorted training table + vocabulary snapshot + release.json (made by `vidlabel build`)
```

## A first look

```python
from vidlabel import Dataset, VideoMetadata

ds = Dataset.create("tour")
ds.add_video(VideoMetadata(video_id="clip", frame_count=300, fps={"num": 30, "den": 1}, width=320, height=240))
ds.add_labels(["person", "scene_change"])
ds.add_annotations([
    {"kind": "box", "label": "person", "start_frame": 10, "box": (20, 30, 80, 150), "track_id": 1,
     "origin": "model", "tool": "my-detector", "confidence": 0.93},
    {"kind": "marker", "label": "scene_change", "start_frame": 120, "end_frame": 150, "origin": "human"},
], "clip")
assert ds.validate() == []
release, path = ds.build()
print(release.release_id, release.n_rows)
```

## Where this wiki comes from

These pages are generated from the `docs/` folder of the repository, where every runnable example is executed by the test suite and
every link is checked. To fix a page, change `docs/`, not the wiki ([Development](Development#the-github-wiki)).
