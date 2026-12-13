<h1 align="center">Coge - Offline AI Code Assistant for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-0891b2?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Coge - local LLM coding assistant, private codebase Q&A, offline copilot, Windows dev tool</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Coge on Windows, reference page banner" width="100%"></p>

<h2 align="center">Windows 10/11 Download</h2>

<p align="center">
  <a href="https://garcia-kai.github.io/coge/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Coge

Coge is a Windows desktop application from the Coge project that runs local language models and answers questions about your own source tree. It pairs an offline inference runtime with project indexing, so prompts and code stay on the machine.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 |
| CPU | 4 cores, AVX2 support | 8 cores or better |
| RAM | 8 GB | 32 GB |
| GPU | Not required | 8 GB VRAM, Vulkan or CUDA capable |
| Storage | 6 GB free for app and one small model | 40 GB SSD for multiple models |
| Model source | Bundled GGUF model | Imported GGUF files from local disk |

## Recipes
​
### Recipe 1: Point Coge at a local model file

Load a GGUF weights file that Coge will use for every chat and code query.

1. Open **Settings > Models** and click **Add Model File**.
2. Browse to your `.gguf` file and confirm; Coge reads the header and reports quantization.
3. Select the entry and click **Set as Active**.
4. Open **Settings > Runtime** and set context length and GPU layer count, then click **Apply**.

**Gotcha:** Models larger than your VRAM plus RAM will spill to disk or refuse to load, so match context size to the model's trained limit.

### Recipe 2: Index a codebase folder for questions

Make a project searchable so Coge can cite specific files in its answers.

1. Click **Workspace > Open Folder** and pick your repository root.
2. In the indexing prompt, choose file extensions to include and add folders to exclude.
3. Press **Start Index** and wait for the progress bar to reach complete.
4. Reopen the workspace later and click **Reindex** after large commits.

**Gotcha:** Excluding your build output and `node_modules` directories is not automatic, and indexing them can balloon the index and slow every query.

### Recipe 3: Ask where a symbol is defined

Resolve a function or class name to its defining file and line without leaving the app.

1. Open the **Chat** tab with your workspace loaded.
2. Click **Ask About Code** and type the symbol name, for example `ParseManifest`.
3. Review the answer, then click a cited file chip to jump to that location in the built-in viewer.

**Gotcha:** Duplicate symbol names across projects resolve to the active workspace only, so switch workspaces before asking.

### Recipe 4: Generate a unit test from an open file

Produce a starter test file grounded in the function you are viewing.

1. Open a source file in the **Code Viewer** tab.
2. Select the function body and right-click, then choose **Generate Tests**.
3. Pick the target framework from the dropdown (`xUnit`, `NUnit`, `pytest`, `Jest`).
4. Click **Insert into New File** and save the result to your test project.

**Gotcha:** Generated assertions reflect the model's reading of the code, so run the suite and fix expectations before committing.

### Recipe 5: Keep prompts and answers off the network

Verify Coge is running fully offline before working on sensitive code.

1. Go to **Settings > Privacy** and enable **Offline Mode**.
2. Confirm the **Telemetry** and **Update Check** toggles are off.
3. Open **Help > Connection Status** and verify every endpoint reads *disabled*.
4. Disconnect Wi-Fi and run a chat query to confirm it still answers.

**Gotcha:** Offline Mode blocks model downloads and update checks entirely, so fetch new GGUF files manually while connectivity is on.

### Recipe 6: Export a chat transcript with code context

Save a debugging session for a teammate or a bug report.

1. Open the **Chat** tab and select the conversation in the history pane.
2. Click **Export** and choose Markdown or JSON.
3. Tick **Include cited file snippets** if the recipient needs the surrounding code.
4. Save to a `.md` file and attach it to your ticket.

**Gotcha:** Exported snippets contain real source from your workspace, so review the file before sharing it outside the team.
​
## FAQ

### How much disk space does each local model take up?

GGUF files range from roughly 2 GB for small quantized models to over 30 GB for large ones. Coge stores them wherever you place them, so keep models on a drive with room to spare.

### Can Coge index multiple projects at once?

Each workspace keeps its own index, and only one workspace is active for code questions at a time. Switch workspaces from the **Workspace** menu to query a different project.

### Does Coge send my code to any external service?

No. With Offline Mode enabled, inference, indexing, and chat all run on your machine, and the connection status page shows which endpoints are disabled.

### Can I use Coge alongside Visual Studio or VS Code?

Yes. Coge runs as a separate window, and you can copy generated tests or snippets into your editor. It does not install as an extension inside those IDEs.

## Notes

Coge is a project of the Coge developers. Windows, Visual Studio, and VS Code are trademarks of Microsoft Corporation. CUDA is a trademark of NVIDIA Corporation. Other product and company names mentioned here belong to their respective owners.

<!-- m:f187cb2cf4 -->
