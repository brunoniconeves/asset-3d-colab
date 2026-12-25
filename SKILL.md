---
name: asset-3d-colab
description: >-
  Turns a concept image into a textured 3D game asset for SnowOak using Google Colab (Hi3D
  geometry refine) plus a texture step (Meshy by default; TRELLIS.2, MV-Adapter or UltraTex as
  alternatives), bakes the detail and imports it into Unreal. Use when the user asks to "gerar um
  asset 3D", "gerar modelo no Colab", "refinar no Hi3D", "texturizar", compare texture models,
  or put a generated model in the test map.
---

# 3D asset from a concept image (Colab + Meshy + Blender + Unreal)

For perceptual review in SnowOak, follow AGENTS.md and Tools/MediaReview/README.md. Use `--profile materials` for materials or `--profile gear` for equipped clothing, only with a configured key and the API active. Without a key, balance or access, carry on in the normal session without resending. Keep this skill's own checks and approvals.

The user's PC (GTX 1070) cannot run these models, so the GPU work runs on Google Colab through the
`colab` CLI and the rest (Blender bake, Unreal import) runs on the PC.

Working folder, outside the game repo: `C:\SnowOakColab\hi3d\` (`inputs\`, `out\<asset>\`, `ue\`,
all scripts). Reference result: the elder oak, `out\carvalho_A\`, four texture variants in
`Map_AnimalTest`.

## Before using: check the environment

**Agent: do this before the first use on a machine, and again when a command is not found.** Check every
item, show the user what is ready and what is missing (in their language), then guide them through the
missing ones **one at a time**, re-running the check after each. Ask before installing anything. Logins,
passwords, keys, licence acceptance and purchases are done by the user; never print a secret. Do not
start the task while a required item is missing; say which part is blocked.

| Need | Check | If missing |
|---|---|---|
| SnowOak checkout | the working folder is a SnowOak checkout (`SnowOak.uproject` exists) with the `Tools/` folders the skill names | the user clones the game repository (private; needs access) |
| Python | `py -3 --version` (3.11 or 3.12) | `winget install Python.Python.3.12` |
| uv | `uv --version` | `powershell -c "irm https://astral.sh/uv/install.ps1 \| iex"` |
| Colab CLI and login | `colab sessions` answers without a login error | `uv tool install google-colab-cli`, then the user runs `colab usage` and signs in; L4 needs a paid Colab plan with compute units |
| Blender | `blender --version`, or the path to `blender.exe` | `winget install BlenderFoundation.Blender` (use the version the project's .blend files were saved with) |
| Unreal Engine | `Engine\Build\BatchFiles\Build.bat` exists under the Unreal folder of the project's engine version | the user installs that version in the Epic Games Launcher |
| Hugging Face token | a Hugging Face token file where SKILL.md says (check it exists, never print it) | the user creates a token at huggingface.co/settings/tokens, accepts the model licences and saves it |
| Meshy | the Meshy connector or `MESHY_API_KEY` is available (never print it) | the user creates a key at meshy.ai and configures it (uses paid credits) |
| media-review (optional) | skill `media-review` is installed (optional: without its API key, judge the media yourself) | clone brunoniconeves/SnowOak-MediaReview; the key is configured by the user |

### Credentials: where each one goes

**Agent: walk the user through it, step by step, in their language.** Say which file or screen, open it
for them when you can, and say exactly what to paste and to save. **Never ask them to paste a secret in
the chat**, never open, print or echo a file that holds one, never put one in a command line, commit or
log. Check only that it exists (and its size). If a secret shows up in the chat or in git, tell them to
revoke it and create a new one.

- **Colab:** no file to edit. The user runs `colab usage` and signs in on the Google page that opens. Check: `colab sessions`.
- **Hugging Face token** (file, outside any git repository): create it at huggingface.co/settings/tokens
  (type *Read*). Run `New-Item -ItemType Directory -Force "C:\SnowOakColab\hi3d"; notepad "C:\SnowOakColab\hi3d\hf_token.txt"`, the user pastes
  only the token (one line, no quotes), saves and closes. Check, without reading it:
  `(Get-Item "C:\SnowOakColab\hi3d\hf_token.txt").Length -gt 10`
- **Meshy:** preferred is the Meshy connector in the agent's settings (the user signs in there; no file).
  With an API key instead: the user runs `rundll32 sysdm.cpl,EditEnvironmentVariables`, clicks *New* under
  user variables, name `MESHY_API_KEY`, pastes the key as value, OK; then restarts the terminal and the
  agent. Check: `[bool][Environment]::GetEnvironmentVariable('MESHY_API_KEY','User')`
- **MediaReview OpenAI key (optional):** in their own terminal, at the game root, the user runs `py -3 Tools/MediaReview/vault.py save` and pastes the key only in the hidden prompt. It is stored in the Windows credential vault, not in a file.

## Default recipe (the user's pick, 2026-12-11)

Meshy 4K texturing by reference image gave the best result of everything tested. Use it unless
the user asks for an alternative.

1. **Concept.** One clean image of the object: plain contrasting background, no ground disc, no
   loose foliage (background removal eats thin leaves). Meshy `nano-banana-pro` makes or edits one
   (9 credits). Save to `inputs\<asset>.png`.
2. **Coarse mesh.** Either a Meshy mesh (best at keeping approved proportions) passed as
   `--coarse`, or let `hi3d_infer.py` make one with Hunyuan3D-2 mini (prototype only, see licences).
3. **Hi3D refine on Colab** (L4 is enough): `hi3d_setup.py` then
   `hi3d_infer.py --image in.png --out DIR [--coarse mesh.glb] --res 1024 [--rembg]`.
   Output is geometry only, about 1M faces, no UVs. Fresh install about 7 min on L4; 1024 takes
   2.5 to 8 min, peak 13 to 20 GB. Hi3D sculpts fur and bark into the geometry; 512 is milder.
4. **Texture with Meshy by image.** Decimate to about 150k faces, upload so Meshy can fetch it,
   then `meshy_retexture` with `ai_model meshy-7`, 4K PBR, and `multiview_image_urls=[concept]`
   (10 credits). A text prompt alone drifts from the concept; the image reference is what works.
5. **Bake the Hi3D detail** onto the textured mesh:
   `blender -b -P bake_detail.py -- LOW_textured.glb HIGH_refined.glb OUTDIR --ao 0.35`
   (normal + AO from the 1M mesh, Cycles CPU; writes `baked.glb` and before/after stills).
6. **Clean up** if needed: `cut_ground.py` (removes a ground disc), `gain_albedo.py IN OUT GAIN`.
7. **Unreal.** Copy to `ue\SM_<Name>.glb`, then with the editor closed:
   `UnrealEditor-Cmd.exe SnowOak.uproject -run=pythonscript "-script=C:/SnowOakColab/hi3d/ue/ue_import_oak.py name <Name> place X Y groundZ scale yaw" -unattended -AllowCommandletRendering -nosplash`
   It imports to `/Game/Characters/<Name>`, turns Nanite off, sets complex-as-simple collision,
   places the actor in `Map_AnimalTest` and saves the map.
8. **Show it.** `render_clay.py OUTDIR a.glb b.glb --tex --size 800` for same-light comparisons;
   `Tools\AnimalTest\capture.ps1 -Name X -From "x,y,z" -At "x,y,z" -Seconds 4 -Wait 8 -Time 0.4`
   for an in-game shot (`Saved\Gauntlet\animais\X.mp4`).

## Texture alternatives (step 4)

| Option | Licence for a shipped game | Colab | Quality on the oak | Scripts |
|---|---|---|---|---|
| **Meshy by image** (default) | OK | none | Best overall, 4K PBR | Meshy connector |
| **TRELLIS.2** | OK (MIT; nvdiffrast/nvdiffrec have their own terms) | A100 (peak 5 GB, L4 untested) | Sharpest open model; de-lit and dark, apply gain 1.8; hard moss patches | `t2_setup.py`, `t2_run.py`, `t2_texture.py` |
| **MV-Adapter** | OK (Apache-2.0) | L4, about 2 min, about 1.3 CU a session | Close to Meshy, darker, lighting baked in, a few white specks | `mva_setup.py`, `mva_run.py` |
| **UltraTex** | **No.** FLUX.2 is non-commercial: quality reference only | A100, 1K views only | Most faithful to the concept, ties with Meshy | `ut_setup.py`, `ut_patch.py`, `ut_run.py`, `ultratex\*.py` |
| Hunyuan Paint | **No** for a worldwide release (licence excludes EU, UK, South Korea) | L4 | Plain; the user found it poor | `hi3d_setup_paint.py`, `hi3d_texture.py` |

When to pick one: TRELLIS.2 or MV-Adapter when the user wants no Meshy credits spent on an asset
that will ship; UltraTex only to see how far fidelity can go.

UltraTex specifics: it takes 6 world-normal renders plus the concept with alpha and returns 6
albedo views, so it needs our own renderer and projector.
`ultratex\ut_render_normals.py LOW.glb OUTDIR` (views at 2048), upload `bump_normal_world\` and
`oak_ref.webp`, `ut_setup.py`, `ut_patch.py` (keeps the text encoder off the GPU), `ut_run.py`
with `UT_RES=1024`, download `eval_*_result.png`, `ultratex\split_views.py`, then
`ultratex\ut_project.py LOW.glb VIEWDIR OUT.glb 4096 1` and `swap_albedo.py`.
1536 and 2048 run out of memory on the A100 40 GB. Open item: try 2K on the Colab G4 (96 GB,
listed on the user's account but had no capacity) or a rented 80 GB card; H100 is refused on their plan.
Known flaw: black specks where no view sees the surface (root tips).

## Project rules

- **Meshy credits:** free to use for SnowOak, no yes needed per spend (AGENTS.md, 2026-12-25); tell them the cost
  afterwards. If the third try of the same asset is still not good, stop and ask them.
- **Uploading a model to a public host** (Meshy needs a URL): ask per file. They approved Litterbox
  1 h for the oak only.
- **Tokens:** never type, write or repeat a token. Their Hugging Face read token is in
  `C:\SnowOakColab\hi3d\hf_token.txt`; never print it, only `colab upload` it to the VM and read it
  there. Gated repos already accepted on their account: DINOv3, FLUX.2-klein-base-9B, FLUX.2-dev.
- **Colab:** stop the session as soon as the work ends (`colab stop -s NAME`), and tell them the
  balance. A100 costs about 9.6 CU/h. Do not touch sessions you did not start.
- **Order:** install, package the environment to Drive, then generate.
- **Unreal editor:** the import needs it closed. You may close the SnowOak editor or game and open it again without
  asking (AGENTS.md): find its PID and close that one only, by a normal window close first. Respect another
  thread's `Saved/ClaudeEditor.lock` and do not save changes that are not yours.
- **Git:** nothing here is committed unless they ask; `Content/Characters/<Name>` and the map change
  stay local until then.

## Colab CLI notes

`$env:LOCALAPPDATA\direnv\bin\colab.exe`. Use PowerShell (Git Bash mangles `/content`
paths) and set `$env:PYTHONIOENCODING="utf-8"`.

- `new -s NAME --gpu L4|A100`, `exec -s NAME --timeout 0 -f file.py`, `upload`, `download`,
  `status`, `usage`, `stop`, `restart-kernel`. `upload` needs the remote folder to exist.
- `exec` often hangs or loses the connection on long runs. Wrap calls in `Start-Job` with
  `Wait-Job -Timeout`, and start long jobs detached on the VM (`nohup python3 x.py > log 2>&1 &`),
  then poll the log. The kernel keeps `os.environ` between execs.
- **Drive packages** (cut reinstall time): `MyDrive/SnowOakColab/trellis2/t2_env_v2.tar.zst`
  (5.1 GB) and `MyDrive/SnowOakColab/ultratex/ut_env_v1.tar.zst` (3.2 GB). They hold the
  environment, not the model weights, which re-download in about a minute. Restoring has not been
  tested yet.
- **Drive mount** needs the user's click on a Google page that opens in the PC browser and expires in
  about 2 minutes. Start it only when they say they are at the PC; the link cannot be sent to their phone.
  `colab drivemount -s NAME` waits for Enter on stdin, so pipe a delayed Enter. A mount that fails
  can leave the kernel stuck: stop your own leftover `colab.exe` processes and `restart-kernel`.
  Never list their Drive root.

## Install fixes already found

- Hi3D: pin `diffusers==0.31.0` and `huggingface-hub<1`; download weights with `local_dir`.
- Hunyuan Paint: apt CUDA 12.6 nvcc and dev libs (Colab ships CUDA 13);
  `torch.backends.cuda.enable_cudnn_sdp(False)`.
- MV-Adapter (system Python 3.13): `--no-build-isolation` nvdiffrast; `jaxtyping typeguard ninja
  gltflib`; pymeshlab `Percentage` to `PercentageValue`; `pipe.vae.enable_slicing()`;
  `birefnet.to(device).float()`.
- TRELLIS.2: 20 min fresh install on A100; `transformers==4.56.2`; `PYTHONPATH` to the repo;
  the gated background remover is replaced by open BiRefNet.
- Unreal: the importer turns Nanite on and the game shows a faceted fallback, so the script turns
  it off; delete the old asset folder before reimporting or textures are not replaced.
