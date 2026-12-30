# Licences of third-party software in Sylvics

Every text file in this folder is the unmodified licence text of a component that ships in this vault or is compiled into `sylvics-core/main.js`. The table says what each one is, the version shipped, where its source lives and under which licence. Nothing in the Sylvics licence limits the rights these licences give you. Checked again on 26 Dec 2026 for Sylvics Core 0.9.7.

## Community plugins shipped in `.obsidian/plugins/` (copies of their public releases; one of them, Meta Bind, with a change that is described below)

| Plugin (folder) | Version | Licence | Source |
|---|---|---|---|
| Dataview (`dataview`) | 0.5.68 | MIT | https://github.com/blacksmithgu/obsidian-dataview |
| Templater (`templater-obsidian`) | 2.20.5 | AGPL-3.0 | https://github.com/SilentVoid13/Templater |
| Meta Bind (`obsidian-meta-bind-plugin`) | 1.4.15 | GPL-3.0 | https://github.com/mProjectsCode/obsidian-meta-bind-plugin |
| Homepage (`homepage`) | 4.4.4 | MIT | https://github.com/mirnovov/obsidian-homepage |
| PropMove (`propmove`) | 1.19.0 | MIT | https://github.com/SHU-red/propmove |
| Pretty Properties (`pretty-properties`) | 1.10.19 | MIT | https://github.com/anareaty/pretty-properties |
| Style Settings (`obsidian-style-settings`) | 1.0.9 | GPL-3.0 | https://github.com/obsidian-community/obsidian-style-settings |
| Emoji Toolbar (`obsidian-emoji-toolbar`) | 1.0.0 | BSD-3-Clause | https://github.com/oliveryh/obsidian-emoji-toolbar |
| Collapse All (`obsidian-collapse-all-plugin`) | 2.1.0 | MIT | https://github.com/Nathonius/obsidian-collapse-all |
| Sidebar Toggler (`obsidian-sidebar-toggler`) | 0.4.1 | MIT | https://github.com/chrisgrieser/obsidian-sidebar-toggler |
| Outliner (`obsidian-outliner`) | 4.10.1 | MIT | https://github.com/vslinko/obsidian-outliner |
| Recent Files (`recent-files-obsidian`) | 1.7.10 | GPL-3.0 | https://github.com/tgrosinger/recent-files-obsidian |

The GPL and AGPL plugins are included with their licence text here, and their complete source code is at the linked repositories at the version shown. They are exactly as published, except **Meta Bind 1.4.15**, which Sylvics changed in one function in 2026: a link that you choose in a field is written with the short name of the note instead of its whole path. The changed function, as source, is in `Meta Bind - what Sylvics changed.md` in this folder, under the same licence (GPL-3.0). If you prefer, delete their folders and install them from Obsidian's community store: the vault works the same.

## Theme and CSS snippets

| Item | Version | Licence | Source |
|---|---|---|---|
| AnuPpuccin theme (`.obsidian/themes/AnuPpuccin`; the drawings of its extra checkboxes were replaced by icons of Lucide, ISC licence, https://lucide.dev) | 1.4.2 | GPL-3.0 | https://github.com/AnubisNekhet/AnuPpuccin |
| AnuPpuccin Themes Extended.css (`.obsidian/snippets`) | from the same repository | GPL-3.0 | https://github.com/AnubisNekhet/AnuPpuccin |
| Komorebi Dashboard.css (`.obsidian/snippets`) | from the Dashboard Gallery | MIT | https://github.com/InlitX/Obsidian-Dashboard-Gallery |

## CSS compiled into `sylvics-core/styles.css`

| Item | Licence | Source |
|---|---|---|
| Obsidian Colored Sidebar Items 2.0.0, by CyanVoxel (adapted: folder colours of the sidebar) | MIT | https://github.com/CyanVoxel/Obsidian-Colored-Sidebar |
| Komorebi Dashboard, by InlitX (adapted: the floating sidebars and bottom dock) | MIT | https://github.com/InlitX/Obsidian-Dashboard-Gallery |

## Libraries compiled into `sylvics-core/main.js`

| Library | Version | Licence | Source |
|---|---|---|---|
| three.js (with examples/jsm controls and post-processing) | 0.185.1 | MIT | https://github.com/mrdoob/three.js |
| Svelte runtime | 5.57.0 | MIT | https://github.com/sveltejs/svelte |
| Chart.js | 4.5.1 | MIT | https://github.com/chartjs/Chart.js |
| @kurkle/color | 0.3.4 | MIT | https://github.com/kurkle/color |
| Transformers.js (@xenova/transformers) | 2.17.2 | Apache-2.0 | https://github.com/xenova/transformers.js |
| ONNX Runtime Web | 1.14.0 | MIT | https://github.com/microsoft/onnxruntime |
| js-yaml | 5.2.1 | MIT | https://github.com/nodeca/js-yaml |
| marked | 17.0.6 | MIT (with parts under the BSD-style Markdown.pl licence, in the same file) | https://github.com/markedjs/marked |
| @huggingface/jinja | 0.2.2 | MIT | https://github.com/huggingface/huggingface.js |
| fflate | 0.8.3 | MIT | https://github.com/101arrowz/fflate |
| Fraunces and Inter (the two typefaces of “Now”) | 2026 | OFL-1.1 | https://github.com/undercasetype/Fraunces, https://github.com/rsms/inter |
| Moment.js | 2.31.0 | MIT | https://github.com/moment/moment |
| clsx | 2.1.1 | MIT | https://github.com/lukeed/clsx |
| esm-env | 1.2.2 | MIT | https://github.com/benmccann/esm-env |

## Downloaded at run time only when you turn the feature on (not in this download)

| Component | Licence | Source |
|---|---|---|
| ONNX Runtime Web WebAssembly binaries 1.14.0 (semantic search), from cdn.jsdelivr.net | MIT | https://github.com/microsoft/onnxruntime |
| Embedding model `Xenova/paraphrase-multilingual-MiniLM-L12-v2` (semantic search), from huggingface.co | Apache-2.0 (base model) | https://huggingface.co/Xenova/paraphrase-multilingual-MiniLM-L12-v2 |

## Obsidian

Sylvics is an independent product for Obsidian. It is not affiliated with, endorsed by or sponsored by Obsidian (Dynalist Inc.). Obsidian is not included and is used under its own terms: https://obsidian.md/terms
