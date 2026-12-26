# nlpp-localization-workbench

Volunteer localization workbench for **New Love Plus+** English patching.

**You do not need Python or a download.** Open the **[online workbench](https://czyrustuazon.github.io/nlpp-localization-workbench/)**. It always has the newest build.

Prefer a local copy? Download the [zip](https://github.com/czyrustuazon/nlpp-localization-workbench/archive/refs/heads/main.zip), unzip all of it, and open **`index.html`**.

| Open this | What it is |
|-----------|------------|
| **`index.html`** | Tabbed hub (Scripts / Strings) |
| `kit/NLPP_Translate.html` | Dialogue for **Nene `a*`**, **Rinko `k*`**, **Manaka `t*`**, **common `p*`**. The edit box is the patcher's current English |
| `kit/NLPP_Translate_Strings.html` | **SMS** (all three heroines). TRB rows appear only when that Japanese string is not already translated |

1. Open the [online workbench](https://czyrustuazon.github.io/nlpp-localization-workbench/) or your local **`index.html`**
2. Use the **Scripts / Strings** tabs
3. Translate → **Save progress**
4. Post the downloaded JSON in Discord

The page checks for a newer `version.json`. **Check for updates** runs the same check. When a newer build is published, the page locks. Online, press **Reload**. A local copy links to the online workbench instead. If you have unsaved edits, a warning appears and the lock waits until you **Save progress**. To carry on from a saved JSON, load it from **Advanced** in the Scripts or Strings tab.

**"File not found" in the browser?** That local copy was moved or deleted, so the page cannot run or show the update prompt. Open the [online workbench](https://czyrustuazon.github.io/nlpp-localization-workbench/). Saved JSON files still work.

Post saved JSON in
   **[#translated-work-to-review](https://discord.com/channels/1536915629787840572/1545180296343715891)**

### Terms for translations

By posting translations, you agree they can be used, edited and published in [NewLovePlusPlusEngPatcher](https://github.com/czyrustuazon/NewLovePlusPlusEngPatcher) under its [MIT License](https://github.com/czyrustuazon/NewLovePlusPlusEngPatcher/blob/main/LICENSE). You keep the copyright in your own work and will be credited.

### Quick coverage

| Tab | Includes | Does not include |
|-----|----------|------------------|
| Scripts | Every contentful script. **Needs translation** is Japanese still in the edit box, plus an unedited Gemini pass | Empty stubs |
| Strings | **SMS**, and a TRB line only while the patcher has no translation for that exact Japanese | Strings already in the patcher's translation table |

Keep game tokens unchanged: `▲高嶺＊＊▲` / `▲主人公＊▲`, `※`, `▼`. Translate `●` as I / me / my. Left in, the game shows 俺 or 僕.

Every English script line must fit the game: 30 columns in the talk window, 26 on a choice button. Letters, digits, spaces, and ASCII marks count 1; `？`, `…`, `！` and other wide marks count 2; a name token like `▲高嶺＊＊▲` counts 10. Press Enter to break a long line. Save is blocked while an edited line is too wide.

Reviewed scripts leave the work queue once they are integrated. **Armando Esteban Quito** translated Nene's first day at Dixie's (`a000`); that script is done. He also translated lines in `a002`, `a004`, and `a005`, and Nene's date cancellation calls, hair and outfit reactions, date outings, and childhood talks (`a006`, `a007`, `a011`, `a012`); those scripts are done. **Dnnz.Cstr** translated Rinko's hair and outfit reactions in `k007`; some lines there still need a pass. Each line card says whose English ships on it: the contributor, Gemini, or the 2016-17 community translation, and whether review edited it.

More detail: [`kit/README.md`](kit/README.md).

**Maintainers:** `python tools/sync_workbench.py` in EngPatcher. See `docs/technical.md` §20.
