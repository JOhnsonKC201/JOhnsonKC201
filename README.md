# Johnson K C

**Machine learning research engineer.** Computer Science, Morgan State University, Class of 2027. Baltimore, Maryland.

Email: [johnsonkc201@gmail.com](mailto:johnsonkc201@gmail.com)\
LinkedIn: [linkedin.com/in/johnsonkc](https://www.linkedin.com/in/johnsonkc)

**Currently seeking:** full-time roles starting May 2027 in machine learning research, ML engineering, or software engineering.

## About

I am training to be a machine learning research engineer: the person who takes a method out of a paper, implements it correctly, proves it matches the reference, and turns it into code the rest of the lab can build on.

That one goal shapes everything below. My research is in optimal transport and geometric machine learning. My open-source work goes upstream into the scientific Python stack those methods run on. My projects are where I practice getting a model out of a notebook and into something people actually run.

I graduate in Spring 2027 with a 4.0 GPA.

## Research

**Machine Learning Researcher**, Morgan State University, NIH NIDA R21\
Advised by Dr. Pilhwa Lee. Extending optimal transport gradient flows onto symmetric positive definite matrices, applied to brain connectivity. I implemented a published sliced Wasserstein flow on the SPD manifold, validated it against our own log-domain formulation, and built the test suite that keeps both implementations honest.

**Machine Learning Researcher**, UC San Diego HDSI, STARS 2026\
Advised by Dr. Duncan Watson-Parris, in the climate modeling group. Online bias correction for JAX-based general circulation model physics.

**NLP Research Intern**, Luminoso Technologies\
Enterprise natural language processing and text analytics tooling.

**Break Through Tech AI Fellow**, Cornell Tech, Machine Learning Foundations track, 2026/27 cohort.\
AI Studio project with Microsoft: groundwater level forecasting from time series. I built the [feature engineering](https://github.com/Break-Through-Tech/Microsoft-4B-groundwater-timeseries-prediction-using-AI/pull/7) (time, rainfall, and water level history features), the [daily and monthly visualizations](https://github.com/Break-Through-Tech/Microsoft-4B-groundwater-timeseries-prediction-using-AI/pull/8), an [LSTM forecaster](https://github.com/Break-Through-Tech/Microsoft-4B-groundwater-timeseries-prediction-using-AI/pull/13) that I later [extended to 30 days ahead, with a hyperparameter sweep and permutation feature importance](https://github.com/Break-Through-Tech/Microsoft-4B-groundwater-timeseries-prediction-using-AI/pull/21), [per-well decision tree](https://github.com/Break-Through-Tech/Microsoft-4B-groundwater-timeseries-prediction-using-AI/pull/20) and [feed-forward network](https://github.com/Break-Through-Tech/Microsoft-4B-groundwater-timeseries-prediction-using-AI/pull/22) models, and the [evaluation that scores every model against a persistence baseline](https://github.com/Break-Through-Tech/Microsoft-4B-groundwater-timeseries-prediction-using-AI/pull/14), with a [7-day comparison on a single well](https://github.com/Break-Through-Tech/Microsoft-4B-groundwater-timeseries-prediction-using-AI/pull/16) and an [update for the per-well models](https://github.com/Break-Through-Tech/Microsoft-4B-groundwater-timeseries-prediction-using-AI/pull/23). On 1-day-ahead forecasts for all 53 wells in 2023, the LSTM is the only model that beats persistence, by about 21%.

## Open source

Most of these are libraries I use in my research, so I fix them upstream when they break. Merged:

| Project | Contribution |
| --- | --- |
| [NVIDIA Earth2Studio](https://github.com/NVIDIA/earth2studio/pull/1476) | Read snow depth and snow water equivalent from the right GHCN-Daily station measurements |
| [xCDAT](https://github.com/xCDAT/xcdat/pull/859) | Fix the time bounds `KeyError` for cftime coordinates without a calendar encoding |
| [Pipecat](https://github.com/pipecat-ai/pipecat/pull/6943) | Speak amounts under one cent instead of reading them as "zero dollars" |
| [evalscope](https://github.com/modelscope/evalscope/pull/1955) | Keep Anthropic model evals working on anthropic SDK 2.x |
| [transformers](https://github.com/huggingface/transformers/pull/46942) | Fix dtype cast in TimesFM 2.5 `ResidualBlock` for quantized weights |
| [open-instruct](https://github.com/allenai/open-instruct/pull/1929) | Document which chat template the released RL Zero checkpoints used |
| [equinox](https://github.com/patrick-kidger/equinox/pull/1253) | Treat JAX and NumPy arrays as interchangeable when deserialising |
| [scanpy](https://github.com/scverse/scanpy/pull/4256) | Use the non-zero median as `target_sum` on the sparse normalization path |
| [anndata](https://github.com/scverse/anndata/pull/2571) | Suggest the correct store class when reading a packed zarr store by path |
| [zarr](https://github.com/zarr-developers/zarr-python/pull/4189) | Allow `require_array` to accept a `ZDType` |
| [xarray](https://github.com/pydata/xarray/pull/11477) | Fix stacking of dimensions with falsy names |
| [MLSysBook](https://github.com/harvard-edge/cs249r_book/commit/793e24d1) | Fix the broken-link count: followed redirects no longer count as broken, and DNS, TLS and timeout failures now do |
| [jax-gcm](https://github.com/climate-analytics-lab/jax-gcm/pull/587) | Make `MoistAirColumnState` broadcasting-native, [make `LottMillerSso` work on any horizontal layout](https://github.com/climate-analytics-lab/jax-gcm/pull/589), and [add optional specific-humidity relaxation for nudging](https://github.com/climate-analytics-lab/jax-gcm/pull/767) |
| [sqlite-utils](https://github.com/simonw/sqlite-utils/pull/751) | Honor `--no-headers` for formatted and table output |
| [ai-job-search](https://github.com/MadsLorentzen/ai-job-search/pull/230) | Store standalone count columns as counts rather than indexes |
| [OpenMontage](https://github.com/calesthio/OpenMontage/pull/471) | Key the total-failure guard on failures rather than on skips |
| [yc-oss](https://github.com/yc-oss/open-source-companies/pull/14) | Map unmapped company repositories, and [search placeholder entries when discovering them](https://github.com/yc-oss/open-source-companies/pull/15) |

Under review:

| Project | Contribution |
| --- | --- |
| [PyTorch Geometric](https://github.com/pyg-team/pytorch_geometric/pull/10758) | Fix the `dense_to_sparse` backward pass for three-dimensional input |
| [PyTorch Geometric](https://github.com/pyg-team/pytorch_geometric/pull/10794) | Fix `negative_sampling` when no negative samples are requested |
| [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness/pull/4281) | Warn when `metric_list` names a metric the output type never emits |
| [CuPy](https://github.com/cupy/cupy/pull/10443) | Compute float `remainder`, `floor_divide` and `divmod` the way NumPy does |
| [MuJoCo](https://github.com/google-deepmind/mujoco/pull/3759) | Make bodies attached below a mocap body follow the mocap pose in MJX |
| [LiveKit Agents](https://github.com/livekit/agents/pull/8721) | Accept four-digit years when a voice agent collects a card expiration date |
| [NASA harmony-py](https://github.com/nasa/harmony-py/pull/170) | Keep `request_as_curl` from printing other hosts' cookies, and mask every token cookie |

## Selected projects

**[Echo Flow](https://github.com/JOhnsonKC201/Echo_FLOW)**\
Local-first voice dictation for Windows, and macOS from source. Whisper transcribes on device and a local language model cleans the text, so audio never leaves the machine. It learns your vocabulary and casing from your own corrections, supports 16 languages, and ships with more than 2,500 tests. See the [project site](https://johnsonkc201.github.io/Echo_FLOW/). Python, Whisper, Ollama.

**[pixelpets](https://github.com/JOhnsonKC201/pixelpets)**\
A pixel cat or dog that lives on your desktop, watches your cursor, and reacts when you type. 14 cat coats and a Black Lab, all original art and procedural audio. Snow, autumn leaves, spring petals and fireflies on summer nights drift around it as the seasons change. Right-click it for Quick Tools, a small launcher for everyday tasks that speaks eight languages. Windows installer, macOS beta, or [try it in the browser](https://pixelcat-jet.vercel.app) with no install. JavaScript, Electron.

**[Vesper](https://github.com/JOhnsonKC201/vesper)**\
A voice copilot driven by the Claude Code CLI. Speech recognition and synthesis run locally, it keeps an ambient picture of what the machine is doing, and it needs no API key. Python.

**[Yahtri](https://yahtri.com)**\
Hyperlocal resale marketplace. Listings are generated from a photo by a vision model, with map-first browsing and price-drop alerts. React, FastAPI, Supabase.

**BearBoard**\
Student collaboration platform for Morgan State, with an LLM-backed quiz generator. I led the work that took it multi-worker on a shared Redis backplane and closed a set of critical authentication and rate-limiting issues found in review. React, FastAPI, Postgres.

**Diabetes prediction from sparse EHR data**\
Logistic regression for early Type 2 diabetes detection in low-resource settings. Dataset, model, and write-up.

## Tools

**Machine learning:** PyTorch, JAX, Equinox, scikit-learn, Hugging Face Transformers, NumPy, pandas, Scanpy, AnnData, Whisper\
**Languages:** Python, R, SQL, TypeScript, JavaScript, Bash\
**Systems:** FastAPI, React, Postgres, Redis, Docker, Git, Linux

## Beyond the lab
APEx Honors at NSBE. Tau Sigma and NSLS honor societies. SABCYL Cohort 4 through the Center for Urban Families. Peer mentor for transfer students at Morgan State.

## Contact

The fastest way to reach me is email: **[johnsonkc201@gmail.com](mailto:johnsonkc201@gmail.com)**\
I am also on [LinkedIn](https://www.linkedin.com/in/johnsonkc).


<img width="1317" height="728" alt="dark_mode" src="https://github.com/user-attachments/assets/c87c9690-62b6-4b3a-91a0-253f57166be6" />

