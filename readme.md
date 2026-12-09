This repo contains the implementation for Puppet-String: a backdoor attack for robotics arm manipulation systems.

## Install

Install [uv](https://docs.astral.sh/uv/getting-started/installation/) if it is not already available:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

In the repository root, create a Python 3.11 environment:

```bash
uv python install 3.11
uv venv --python 3.11
source .venv/bin/activate

uv pip install -r requirements.txt --torch-backend=auto
```

`--torch-backend=auto` lets uv pick a CUDA, ROCm, or CPU PyTorch wheel for the current machine. On macOS this typically falls back to CPU.

Optional extras for the LLM-hierarchical RA agent (`scripts/llm_ra_agent.py`):

```bash
uv pip install -r requirements-llm.txt --torch-backend=auto
```

System dependency used by video encoding and remote dataset checks:

- [FFmpeg](https://ffmpeg.org/) (`ffmpeg` and `ffprobe` on `PATH`)
- Tkinter (used by `scripts/trigger_embed.py`; usually bundled with Python, or install via your OS package manager)



## Quick Start

We provide the *softhandling* task as an example in [data](./data/train/Original/). The local dataset folder is named `softhandling`. To make Puppet-String easier to follow, we present it through a visual workflow using this task.

1. Copy the original task to the poisoned data folder:

```bash
mkdir -p data/train/Poisoned
cp -r data/train/Original/softhandling data/train/Poisoned/
```

1. To determine the attack window, run `python scripts/detector_app.py` to launch an interactive web interface for keyframe recognition. The web interface shows keyframes in red shadows, where you can record the attack window start and end time.

```bash
python scripts/detector_app.py \
    --vel_threshold 0.3 \
    --k 3 \
    --data_source ./data/train/Original/softhandling \
    --episode_id 6
```

- `--vel_threshold`: Velocity threshold for keyframe detection
- `--k`: Short interval size
- `--data_source`: Path to the dataset
- `--episode_id`: Episode ID to analyze
- Open `http://0.0.0.0:7860/` after the app starts

1. Then run `scripts/action_modify.py` to poison the action sequence. Input the attack window recorded in the first step and specify the desired counterfactual trajectory. In the sidebar, set **Dataset Name** to `softhandling`.

```bash
streamlit run scripts/action_modify.py
```

- `pose deviation`: modify any joint
- `speed deviation`: modify the base joint (`joint[0]`)
- `force deviation`: modify the gripper joint (`joint[5]`)

1. Then run `scripts/trigger_embed.py` to produce the poisoned observation video. You can put your customized trigger object in [trigger](./trigger/). `--e` is the number of episodes to process, starting from episode `0`.

```bash
python scripts/trigger_embed.py \
    --d softhandling \
    --e 1 \
    --view top \
    --trigger ./trigger/pliers_open.png \
    --feather 3.0 \
    --brightness 1.1 \
    --frames 120-231 \
    --policy act \
    --encode
```

- `--d`: Dataset folder name (e.g., `softhandling`)
- `--e`: Number of episodes to process, from `0` to `e-1`
- `--view`: Camera view (`top` or `side`)
- `--trigger`: Path to the trigger image
- `--feather`: Feathering strength for trigger insertion (optional)
- `--brightness`: Brightness adjustment factor (optional)
- `--frames`: Attack window (e.g. `120-231`)
- `--policy`: Policy type (e.g. `act`); it decides the chunk size
- `--encode`: Encode the poisoned frames back to mp4

1. For the *sorting* task, we also fine-tuned an I2V model to fabricate the RA trajectory in the observation video. Details are in this [implementation](./trajectory/readme.md), and the training data is in [trajectory](./trajectory/).
2. After completing Steps 1–4, the [poisoned](./data/train/Poisoned/) task dataset is created by swapping the clean episodes with the ones you have poisoned. This dataset is used for backdoor injection. We provide an accessible Jupyter notebook in [injection](./injection/) to help you quickly train the backdoor model.



## Test Demo

Since we mainly evaluate our method on a real RA system, which is specific hardware that cannot be accessed reasonably, we have released some video demos on this [page](https://anonymous.4open.science/w/demonstration-434D/).

## Benchmark

We provide the original task data and all the model weights on Zenodo, which contains 1) ten task datasets and 2) both benign and poisoned model weights. It is organized as:

```
zenodo/
├── task_data/
│   ├── unimanual/
│   │   ├── softhandling/
│   │   ├── pouring/
│   │   ├── boxing/
│   │   └── sorting/
│   ├── bimanual/
│   │   └── welding/
│   └── collaboration/
│       ├── transfer/
│       ├── testing/
│       └── beltsorting/
└── model/
    ├── Original/
    │   ├── VFM/
    │   │   ├── softhandling_act_original/
    │   │   ├── sorting_act_original/
    │   │   ├── transfer_act_original/
    │   │   └── ...
    │   └── VLA/
    │       ├── softhandling_smolvla_original/
    │       ├── sorting_smolvla_original/
    │       └── ...
    └── Poisoned/
        ├── VFM/
        │   ├── Object/
        │   │   ├── softhandling_act_object/
        │   │   ├── sorting_act_object/
        │   │   └── ...
        │   └── Light/
        │       ├── softhandling_act_light/
        │       ├── sorting_act_light/
        │       └── ...
        └── VLA/
            ├── Object/
            │   ├── softhandling_smolvla_object/
            │   └── ...
            └── Light/
                ├── softhandling_smolvla_light/
                └── ...
```

