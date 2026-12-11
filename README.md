# LangCore Live2D Accessories Template · 自定义配饰素材模板仓库

Official template repository for hosting your own custom transparent PNG accessories for **[LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio)** — zero server uploads required.

用于为 **[LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio)** 托管自定义透明 PNG 配饰素材的官方模板仓库，无需上传至中心服务器。

## Quick Start · 快速开始

1. Click **"Use this template"** (使用此模板) at the top right to create your own public repository (e.g. `your-name/my-live2d-accessories`).
2. Put your transparent PNG files (recommended `<= 512×512`, `<= 300 KB`) inside `assets/`.
3. Register each item in [`accessories.json`](./accessories.json):
   - `id`: unique lowercase identifier
   - `name`: string or locale map (`zh-CN`, `en`, etc.)
   - `file`: relative path under `assets/` (PNG only, no `..`)
   - `anchor`: `"head"` | `"body"` | `"float"`
   - `x`, `y`, `scale`: default placement in eye-unit coordinates
4. Load your repository in **LangCore Live2D Studio**:
   - **Auto-load via URL query**: `https://langcore-live2d-studio.togetherconsider.workers.dev/?accessories=owner/repo` (optional branch/tag: `owner/repo@main`)
   - **Manual load in Studio**: Open the Accessories panel and enter `owner/repo` (or the full GitHub repo URL).

## Disclaimer · 免责声明

Third-party accessory repositories are hosted, curated, and maintained independently by their respective authors. **LangCore Live2D Studio** does not host, endorse, or assume responsibility for any content in third-party repositories. Please ensure you have the right to publish and share any artwork you place in your repository.

第三方配饰仓库由对应作者自行托管与维护，**LangCore Live2D Studio** 不托管、不背书，也不对任何第三方仓库中的素材内容承担责任。请确保你对自己仓库中发布的素材拥有合法授权。
