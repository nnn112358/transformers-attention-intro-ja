# Transformerとアテンション機構の理解：応用数学者のための入門（日本語訳HTML）

Michel Fabrice Serret 氏による入門論文 *Understanding Transformers and Attention Mechanisms: An Introduction for Applied Mathematicians* ([arXiv:2604.00965v1](https://arxiv.org/abs/2604.00965)) の日本語HTML版です。

## ブラウザで読む（GitHub Pages）

- **公開ページ**: https://nnn112358.github.io/transformers-attention-intro-ja/

## 内容構成

1. **はじめに**（トークン化・語彙・埋め込み）
2. **アテンション機構**（一般的なアテンション、スケーリング付き指数カーネルとソフトマックス、マルチヘッド・アテンション）
3. **Transformerアーキテクチャ**（エンコーダ層・デコーダ層・Pre-LN / RMSNorm・因果マスク付きアテンション・クロスアテンション・BERT / GPT）
4. **KVキャッシング、圧縮、およびアテンションの最適化**（ストリーミングアテンション、GQA、DeepSeek-V2 の MLA と RoPE）
5. **謝辞・参考文献**

## ファイル構成

- `index.html` / `main_ja.html`：日本語訳HTML（MathJax 3による数式レンダリング・目次・図クリック拡大・ダークモード対応）
- `images/*.svg`：`Figures/*.pdf` をベクターSVGへ変換した図版
- `main.tex`, `Figures/`, `references.bib`, `main.bbl`, `arxiv.sty`：元の arXiv LaTeX ソース

## 原論文

- **Title**: Understanding Transformers and Attention Mechanisms: An Introduction for Applied Mathematicians
- **Author**: Michel Fabrice Serret (Paul Scherrer Institute, Switzerland)
- **arXiv**: [arXiv:2604.00965v1](https://arxiv.org/abs/2604.00965)
