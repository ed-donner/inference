# Qwen3.8-27B on the Beelink SEi14 (Core Ultra 9 185H, 32 GB, Ubuntu)

What to expect on this hardware: the model runs on the Intel Arc integrated GPU
and CPU, both limited by DDR5 memory speed. Generation runs at roughly 3-5
tokens/second. Chat is comfortable; OpenCode works but each agent turn starts
with a long prompt-processing pause (a minute or more), so a phase takes a
while. 8-bit does not fit in 32 GB (the weights alone are ~29 GB); the upgrade
path on this box is Q6_K (~22 GB), below.

Assumes a monitor and desktop Ubuntu — the LM Studio app is needed for the
model download and the chat template step. Everything downloads directly on the
box; no USB transfers needed.

## Setup

1. Check AppImage support (needed to run LM Studio; not present on stock
   Ubuntu 24.04): `dpkg -s libfuse2t64` — if it doesn't say
   "install ok installed", install it:

   ```
   sudo apt update
   sudo apt install -y libfuse2t64
   ```

   (On Ubuntu 22.04 the package is called `libfuse2`.)
   Vulkan drivers for the Intel GPU normally ship with desktop Ubuntu — no
   install needed. To confirm: `dpkg -s mesa-vulkan-drivers` should say
   "install ok installed"; if it doesn't, `sudo apt install -y
   mesa-vulkan-drivers`. LM Studio's hardware page is the final check — it
   should list the Intel Arc GPU after install.
2. Download the Linux AppImage from [lmstudio.ai](https://lmstudio.ai), then:

   ```
   chmod +x LM-Studio-*.AppImage
   ./LM-Studio-*.AppImage
   ```

   On Ubuntu 24.04, expect an error mentioning `chrome-sandbox` being "owned by
   root with mode 4755". Ubuntu restricts the sandboxing mechanism Electron apps
   use; allow it and launch again:

   ```
   echo 'kernel.apparmor_restrict_unprivileged_userns = 0' | sudo tee /etc/sysctl.d/60-apparmor-userns.conf
   sudo sysctl --system
   ```

3. With LM Studio open, check the CLI in a terminal: `lms --version`.
   If not recognized, run `~/.lmstudio/bin/lms bootstrap` once and open a new
   terminal.
4. Install Node and Git:

   ```
   curl -fsSL https://deb.nodesource.com/setup_22.x | sudo bash -
   sudo apt install -y nodejs git
   ```

5. Optional but useful — Mission Center, a graphical system monitor (CPU, memory,
   and Intel GPU usage, per process):

   ```
   sudo apt install -y flatpak
   flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
   flatpak install -y flathub io.missioncenter.MissionCenter
   ```

   Log out and back in once so it appears in the launcher. Watching it during
   generation shows whether the model is running on the GPU or the CPU, and the
   memory graph shows the 18 GB arrive when the model loads.

## Step 1: model and chat

1. In LM Studio's Discover tab, search `Qwen3.8-27B`, pick the upload by
   **unsloth** called **Qwen3.8-27B-GGUF**, choose **Q4_K_M** (18 GB), download.
2. Load it with a 16k context — smaller than on a Mac or big GPU, chosen to keep
   memory comfortable and the prompt-processing pauses shorter:

   ```
   lms load qwen3.8-27b -c 16384 --gpu max --speculative-draft-mtp -y
   ```

   If loading with `--gpu max` fails or is unstable (integrated GPUs share
   system memory and the driver caps how much they can claim), fall back to
   CPU: replace `--gpu max` with `--gpu off`. On this machine both end up
   limited by memory speed, so the difference is modest.
3. Chat in the app. Expect 3-5 tokens/second and a visible thinking pause
   before each answer.

## Step 2: template and OpenCode

1. Install the fixed chat template: open
   [chat_template.jinja](https://huggingface.co/froggeric/Qwen-Fixed-Chat-Templates/resolve/main/chat_template.jinja)
   in the box's browser, copy all of it, then in LM Studio: My Models -> gear
   icon -> Load -> Advanced Load Params -> Chat Template -> paste and save.
2. Reload so it takes effect:

   ```
   lms unload --all
   lms load qwen3.8-27b -c 16384 --gpu max --speculative-draft-mtp -y
   ```

3. Start the server: `lms server start -p 1234`
4. Install OpenCode and get the project:

   ```
   sudo npm install -g opencode-ai
   git clone https://github.com/ed-donner/store
   cd store
   opencode
   ```

5. Tell Qwen: `Deliver Phase 1 of the spec`. Budget real time for this — at
   this speed a phase can take an hour. One phase per fresh session, same as
   on the Mac.

## Upgrading quality later (instead of 8-bit)

Q8 needs ~29 GB for weights and does not fit. Q6_K is the step up that does:
in Discover, download the **Q6_K** option of the same unsloth model (~22 GB),
then load it with a smaller context to stay inside memory:

```
lms load qwen3.8-27b-q6_k -c 8192 --gpu off -y
```

(Check the exact model key with `lms ls` after downloading. Expect it to be
slower than Q4 — there is more data to read per token.)

If speed matters more than polish, the faster direction is a MoE model:
Qwen3.6-35B-A3B activates only ~3B parameters per token and runs several times
faster on this class of machine, at some cost in quality.
