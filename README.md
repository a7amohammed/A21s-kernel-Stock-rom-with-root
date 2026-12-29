# 🌈 A21s (SM-A217F) Stock ROM Kernel with KernelSU-Next 🔥

![Platform](https://img.shields.io/badge/Device-SM--A217F-blue?style=for-the-badge&logo=samsung)
![Kernel](https://img.shields.io/badge/Kernel-4.19-orange?style=for-the-badge&logo=linux&logoColor=white)
![Root](https://img.shields.io/badge/Root-KernelSU--Next-green?style=for-the-badge)
![Build](https://img.shields.io/badge/Build-GitHub%20Actions-purple?style=for-the-badge&logo=githubactions&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-@Mohammed--a21s--legend-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)

GitHub Actions workflow that builds a kernel for the **Samsung Galaxy A21s (SM-A217F, Exynos 850, Linux 4.19)** with **KernelSU-Next**, and packages it as a flashable **AnyKernel3** zip. ⚡

📦 **Repository:** https://github.com/a7amohammed/A21s-kernel-Stock-rom-with-root
💬 **Telegram:** [@Mohammed-a21s-legend](https://t.me/Mohammed-a21s-legend)

---

## ⚠️ Warning 🚨

> Flashing a custom kernel can **break boot**, **void warranty**, or **trip Knox**.
> 💾 **Back up your current `boot.img` before flashing anything.** You are responsible for what you flash.

---

## 🛠️ What the workflow does ⚙️

### 🔍 1. Preflight
- ✅ Validates inputs
- 🌐 Checks that the toolchain URL, KernelSU-Next setup script, and AnyKernel3 are reachable
- 🌿 Confirms the kernel branch exists with `git ls-remote`

### 🏗️ 2. Build
- 🧹 Frees runner disk space and restores a cached toolchain
- 🔓 Runs the KernelSU-Next setup script and checks its symlink
- 🩹 Optionally applies a SUSFS patch (dry run first, fails on any `.rej` 🚫)
- ⚙️ Configures the kernel and forces on:
  - `CONFIG_KSU`
  - `CONFIG_ZRAM` / `CONFIG_ZRAM_DEF_COMP_LZ4`
  - `CONFIG_CRYPTO_LZ4`
- 🧪 Asserts those symbols are set in the final config
- 🔨 Builds with ccache ⚡ and checks the kernel image exists
- 📦 Packages an AnyKernel3 zip
- 🔐 Writes SHA-256 sums, a manifest, and a job summary
- ⬆️ Uploads everything as artifacts

### 🎉 3. Release *(optional)*
- 🚀 Publishes the zip and checksums to a GitHub Release when you give a `release_tag`

---

## ▶️ How to run it 🎮

1. 📋 Copy the workflow to `.github/workflows/build-a21s-ksun.yml`
2. 🖱️ Go to **Actions → Build A217F Kernel (KernelSU-Next) → Run workflow**
3. ✍️ Fill in the inputs:

| 🎛️ Input | 🔒 Required | 📝 Description |
|---|---|---|
| `defconfig` | ✅ yes | Defconfig under `arch/arm64/configs/` (default `a21s_defconfig`) |
| `kernel_repo` | ✅ yes | Git URL of the kernel source |
| `kernel_branch` | ✅ yes | Branch to build (default `main`) |
| `clang_url` | ✅ yes | URL of a pinned Clang toolchain tarball |
| `ksu_ref` | ✅ yes | KernelSU-Next branch, tag, or commit (default `dev`) |
| `enable_susfs` | ❌ no | Apply SUSFS (default off) 🕶️ |
| `susfs_patch_url` | 🟡 if SUSFS on | Raw URL of the SUSFS 4.19 non-GKI patch |
| `clean_build` | ❌ no | Run `make mrproper` first (default on) 🧽 |
| `release_tag` | ❌ no | Create a GitHub Release with this tag 🏷️ |

---

## 🎁 Outputs 📂

- 🟢 `A217F-KSUNext-YYYYMMDD.zip`: flash with a custom recovery or the manager app
- 🔐 `SHA256SUMS.txt`: verify the zip before flashing
- 🧾 `manifest.json`: kernel release, KernelSU-Next ref, SUSFS status, checksum
- 🐞 `kernel-release.txt` and `build.log`: for troubleshooting

---

## 🚧 Known gaps 🧩

- 🔴 **`path_umount` backport** and **manual hook placement**: not included. They depend on your exact source tree.
- 🔴 **Stock `boot.img` repacking**: not included.
- 🟠 **Samsung security options** (DEFEX, PROCA, FIVE, RKP, TIMA): not modified. Change them only after checking your build log.
- 🟡 **KPROBES**: left as your defconfig sets it. The workflow prints its value.
- 🟡 **AnyKernel3 `a21s` config and DTB path**: check them for your tree. The workflow warns if no a21s DTB is found.

---

## 🩺 Troubleshooting 🔧

- 🌐 **Preflight fails on a URL**: replace it with a mirror GitHub runners can reach.
- 🔓 **`CONFIG_KSU` missing**: the KernelSU-Next setup did not hook into your tree. Check `build.log`.
- 💥 **No kernel image produced**: read the end of `build.log`. The error is usually there.
- 📵 **Phone does not boot**: restore your backed-up `boot.img`, then send the kernel release and `build.log` to [@Mohammed-a21s-legend](https://t.me/Mohammed-a21s-legend).

---

## 💬 Support 🤝

📨 Telegram: [@Mohammed-a21s-legend](https://t.me/Mohammed-a21s-legend)

## 🙏 Credits 🌟

- 🦸 [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next)
- 🧰 [AnyKernel3](https://github.com/osm0sis/AnyKernel3)

---

<p align="center">Made with 💜 for the A21s community 🇪🇬</p>
