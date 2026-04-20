# Mahjong Teaching Materials

Source: [mahjong_teaching.html](mahjong_teaching.html) — a print-styled (landscape 11 × 8.5 in) teaching handout containing Traditional Chinese (CJK) terms.

Rendered via [WeasyPrint](https://weasyprint.org/) to [mahjong_teaching.pdf](mahjong_teaching.pdf).

## Setup

### 1. Python + WeasyPrint

WeasyPrint ≥ 62 needs Python ≥ 3.9. Ubuntu 20.04 ships only Python 3.8, so we use [uv](https://github.com/astral-sh/uv) to provision an isolated Python and venv.

```bash
# Install uv (one-time, user-space)
curl -LsSf https://astral.sh/uv/install.sh | sh

# From the repo root: create .venv with Python 3.12 and install WeasyPrint
uv venv --python 3.12 .venv
uv pip install weasyprint
```

WeasyPrint's native deps (`libpango`, `libcairo`, `libgdk-pixbuf`, `libffi`) are already present on Ubuntu 20.04 by default. If you hit an `OSError` about missing libraries on another system, install them via your package manager (e.g. `sudo apt install libpango-1.0-0 libpangoft2-1.0-0`).

### 2. Chinese (CJK) fonts

The handout uses Traditional Chinese characters (天糊, 九蓮寶燈, 十三么, etc.). Without a CJK font installed, WeasyPrint renders these as `.notdef` blanks and prints a warning per missing glyph.

Install **Noto Sans/Serif CJK TC** (Traditional Chinese) to the user font directory — no sudo required:

```bash
mkdir -p ~/.local/share/fonts
cd ~/.local/share/fonts

curl -LO https://github.com/notofonts/noto-cjk/raw/main/Sans/OTF/TraditionalChinese/NotoSansCJKtc-Regular.otf
curl -LO https://github.com/notofonts/noto-cjk/raw/main/Sans/OTF/TraditionalChinese/NotoSansCJKtc-Bold.otf
curl -LO https://github.com/notofonts/noto-cjk/raw/main/Serif/OTF/TraditionalChinese/NotoSerifCJKtc-Regular.otf

fc-cache -f ~/.local/share/fonts
```

Verify the fonts are visible to fontconfig:

```bash
fc-list :lang=zh-tw
# Expect: Noto Sans CJK TC (Regular, Bold), Noto Serif CJK TC (Regular)
```

**Alternative — system-wide install** (needs sudo):

```bash
sudo apt install fonts-noto-cjk
```

**Why TC and not SC/JP?** The handout uses Hong Kong mahjong terminology in Traditional Chinese. Noto CJK is a single typeface family with per-region variants (SC = Simplified Chinese, TC = Traditional, HK = Hong Kong, JP = Japanese, KR = Korean) that differ in glyph shapes and character coverage. TC covers everything in this document; HK would also work and matches HK-specific glyph conventions more closely.

## Rendering the PDF

```bash
.venv/bin/weasyprint mahjong_teaching.html mahjong_teaching.pdf
```

Or activate the venv first:

```bash
source .venv/bin/activate
weasyprint mahjong_teaching.html mahjong_teaching.pdf
```

A clean render produces no warnings. If you see `WARNING: .notdef glyph rendered for Unicode string unsupported by fonts: "…"`, the CJK font install didn't take — re-run `fc-cache -f` and check `fc-list :lang=zh-tw`.
