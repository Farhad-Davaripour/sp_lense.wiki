# Research4 repository layout

[Home](https://github.com/Farhad-Davaripour/sp_lense/wiki/Home) · [Methods](https://github.com/Farhad-Davaripour/sp_lense/wiki/Research4-Methods) · [Released evidence](https://github.com/Farhad-Davaripour/sp_lense/wiki/Research4-Reproduce)

The [paper guide](https://github.com/Farhad-Davaripour/sp_lense/blob/450008f09d77491e3b166619820616b1412f97d9/paper/README.md) maps the public manuscript's five figures and two tables to public evidence. Start there when interpreting the study.

| Purpose | Location |
| --- | --- |
| Current Word/PDF | [`paper/manuscript/`](https://github.com/Farhad-Davaripour/sp_lense/tree/450008f09d77491e3b166619820616b1412f97d9/paper/manuscript) |
| Figure support and reduced verifiers | [`paper/artifacts/`](https://github.com/Farhad-Davaripour/sp_lense/tree/450008f09d77491e3b166619820616b1412f97d9/paper/artifacts) |
| Readable conversations for the four paper protocols | [`results/`](https://github.com/Farhad-Davaripour/sp_lense/tree/450008f09d77491e3b166619820616b1412f97d9/results) |
| Scenario and training definitions | [`scenarios/`](https://github.com/Farhad-Davaripour/sp_lense/tree/450008f09d77491e3b166619820616b1412f97d9/scenarios) |
| Simulator and bounded company handlers | [`src/`](https://github.com/Farhad-Davaripour/sp_lense/tree/450008f09d77491e3b166619820616b1412f97d9/src) |
| Study identity and source hashes | [`catalog/`](https://github.com/Farhad-Davaripour/sp_lense/tree/450008f09d77491e3b166619820616b1412f97d9/catalog) |

Full simulator states, provider requests, weights, earlier training source, and studies outside this manuscript remain in ignored local storage. The active remote tree omits the retired split-GPU releases, post-hoc matched-five release, pilot records, and older figure versions. Some maintained source modules still share implementation with historical studies; their presence does not add those studies to the current paper.

For new SP-Lense or Research4 inference and fine-tuning, use the user's local Apple-silicon Mac Studio once connected and configured. Past Mac Mini and Mac Studio hardware use is recorded as historical provenance. Any new run needs its own reviewed source and protocol; the [Game storage guide](https://github.com/Farhad-Davaripour/sp_lense/wiki/Research4-Game-Run-Storage) describes local receipts.
