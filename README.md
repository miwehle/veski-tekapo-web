# VeSKi · Lake Tekapo downloads

Public download hosting for the Lake Tekapo landscape. The landscape source project remains separate and private; no application source is published here.

- Website: https://miwehle.github.io/veski-tekapo-web/
- Package: `tekapo_full_detail_streaming-1.zip` (556,433,626 bytes).
- SHA-256: `4f1fd472e04d569ad8d804d63c02bd93934fbb1af5ae8265f9e345a2a58fb420`.
- Terrain: nominal 2 m grid; imagery: 30 cm and 2.4 m plus overview. Default fade: 1 s.
- Data attribution and license information: LINZ and sources listed inside the package (`sources.json` and `texture_sources.json`).

## Publication

The workflow downloads the fixed release asset, verifies its SHA-256 and deploys it through GitHub Pages. The ZIP is a Release asset, not a Git object. Only one package is published on Pages to stay below its 1 GB site limit. Earlier assets can remain in Releases. Future packages should use new release tags and a new verified checksum; do not silently replace published assets.

This is initially a download-path experiment. It does not publish or merge a new VeSKi application. The direct flight link and automatic installation are subsequent work.
