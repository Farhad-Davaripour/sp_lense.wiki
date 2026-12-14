# Study 03 · Historical Databricks workspace

[Wiki home](https://github.com/Farhad-Davaripour/sp_lense/wiki/Home) · [Study 03 replay](https://github.com/Farhad-Davaripour/sp_lense/wiki/Research-3-Reproduction) · [Experiment record](https://github.com/Farhad-Davaripour/sp_lense/wiki/Research-3-Experiments)

Study 03 used Databricks for part of its original workflow. Readers can [recompute the reported scores on CPU](https://github.com/Farhad-Davaripour/sp_lense/blob/bb7319eb752b3d5bbbe47c0e56ed390ec0f647ed/README.md#replay-the-paper-results-on-cpu) using the public evidence. That path requires no workspace access, credentials or model weights. The [current contribution guide](https://github.com/Farhad-Davaripour/sp_lense/blob/main/CONTRIBUTING.md) covers new research compute.

## Source layout

The [Study 03 snapshot](https://github.com/Farhad-Davaripour/sp_lense/tree/bb7319eb752b3d5bbbe47c0e56ed390ec0f647ed) preserves the following parts of the historical implementation.

- `.env.example` · workspace, catalog, Bronze schema, Volume and shared code location.
- `config/` · dataset definitions, frozen recipes, source hashes and experiment-specific data roles.
- `ddl/` · exactly training, validation and heldout table definitions.
- `src/` · research entry points, data persistence, deployment checks and pinned scientific engines.
- `notebooks/` · thin Databricks orchestration importing src.
- `resources/` · readable manual research jobs and the CPU deployment check.
- `paper/` · clean Word and PDF manuscripts, aggregate results and source identities.
- `.github/workflows/ci.yml` · public source checks and deployment from the Research 3 branch.

## Dataset identity

The three tables retain dataset IDs, versions, original row order, hashes and experiment-specific
roles. T1 contains 428 meaning plus 112 workflow response records, not 540 independent scenarios.
W-V16 is an existing development screen. W-H24 was historical heldout confirmation for
fine-tuned 27B A and original fixed steering; later learned corrections reused it for fitting.

The original fixed-steering campaign reclassified at visible text and tool boundaries.
Later learned-controller comparisons froze the initial gate and shared base fallback for
gate-off controls; their control outcomes do not establish intrinsic controller selectivity.

## Persistence and verification

The [persistence module](https://github.com/Farhad-Davaripour/sp_lense/blob/bb7319eb752b3d5bbbe47c0e56ed390ec0f647ed/src/persist_data.py) checked source identities and recorded original data in a managed Volume with corresponding Delta tables. The tables carried dataset identifiers, row order and hashes. The frozen classifier and score comparisons read the same underlying records. Model weights, optimizer states, credentials and private inputs stayed outside the repository.

## Reproduction and shared deployments

The [bundle configuration](https://github.com/Farhad-Davaripour/sp_lense/blob/bb7319eb752b3d5bbbe47c0e56ed390ec0f647ed/databricks.yml) distinguished the reproduction environment from the shared study environment. The reproduction target used separate job names, code paths and deployment state. It read the historical evidence and wrote to a separate output directory for each run.

The [archived workflow](https://github.com/Farhad-Davaripour/sp_lense/blob/bb7319eb752b3d5bbbe47c0e56ed390ec0f647ed/.github/workflows/ci.yml) records the source checks and deployment conditions. The CPU smoke test checked code location, table metadata and Volume access. It did not run a model or establish a scientific result.

The original [resource definitions](https://github.com/Farhad-Davaripour/sp_lense/tree/bb7319eb752b3d5bbbe47c0e56ed390ec0f647ed/resources) preserve job configuration. Reading the archived files or replaying public scores requires no provisioning, update or deletion of cloud resources.
