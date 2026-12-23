# Satoshi Kawasaki

I develop mathematical models to check whether AI outputs satisfy stated requirements. For example, a model can test whether an AI-generated production plan meets a deadline given the available materials and equipment. I also audit AI safety evaluations and verify software.

[Research records](https://mikoto-style.co.jp/en/research/) · [Preprints](PUBLICATIONS.md) · [ORCID](https://orcid.org/0009-0000-9146-6399) · [Discuss a project](https://mikoto-style.co.jp/en/contact/)

<details>
<summary>日本語で読む · 川﨑 暁</summary>

AIの出力が与えられた条件を満たすか、数理モデルで検証する技術を研究開発しています。例えば、AIが提案した生産計画について、原料の在庫や設備の能力を考慮し、納期までに必要な数量を生産できるかを検証します。

以下は私個人の研究・技術実績です。[株式会社ミコト](https://mikoto-style.co.jp/)では、評価基盤の監査、不具合の再現・修正、回帰試験、共同研究のご相談を承ります。

[日本語の検証記録](https://mikoto-style.co.jp/research/) · [お問い合わせ](https://mikoto-style.co.jp/contact/)

</details>

## Selected research and engineering contributions

- **QPLIB and MINLPLib.** I improved the published best-known feasible solutions for 22 QPLIB instances and proved that two other production planning problems have no feasible solution, accompanied by a standalone program that lets others check both proofs. QPLIB recorded the two infeasibility reports on 10 December 2026 and the 22 improved solutions on 21 December 2026; MINLPLib records ten corresponding results (eight new best-known solutions and two `-inf` dual bounds). [QPLIB history](https://qplib.zib.de/) · [QPLIB solution table](https://qplib.zib.de/qplib.solu) · [MINLPLib bounds](https://www.minlplib.org/bounddates.html)

- **SGLang · Merged into main.** I wrote an interface that lets plugins control where a model’s learned weights are stored in memory. I added tests for the order in which SGLang loads the model and assigns memory. [Pull request #43603](https://github.com/sgl-project/sglang/pull/43603) · [Merged commit](https://github.com/sgl-project/sglang/commit/48c36f1078f898925a0d9c8bfa09f89bea8bee97)
- **llm-jp-judge · Merged into `dev/v2.2.1`.** Reusing an output directory in the Japanese LLM evaluation tool could overwrite the recorded model name while keeping an earlier model’s saved answers, scoring them under the new name. I wrote a pre-generation check and `pytest` regression tests; the maintainer merged the patch for the `v2.2.1` release. [Pull request #66](https://github.com/llm-jp/llm-jp-judge/pull/66) · [Merged commit](https://github.com/llm-jp/llm-jp-judge/commit/65009fc5355be1d5ef625b1c8cc09fe0aec14a4d)
- **Optimism · Released in op-reth v2.11.0.** After a blockchain rollback, a request for proof of a past state could return a proof of the latest state. I wrote the fix and regression tests. [Patch and review](https://github.com/ethereum-optimism/optimism/pull/23334) · [Release](https://github.com/ethereum-optimism/optimism/releases/tag/op-reth/v2.11.0)
- **HiGHS · Fix released in v1.16.0.** I reported a case where the optimization software returned 0 as optimal when the exact answer was 1. I verified that the maintainers’ patch restored the correct result. [Reproduction](https://github.com/ERGO-Code/HiGHS/issues/3387) · [Verification](https://github.com/ERGO-Code/HiGHS/pull/3408#issuecomment-6152858701) · [Release](https://github.com/ERGO-Code/HiGHS/releases/tag/v1.16.0)

[Detailed technical notes and work under review](RESEARCH.md)

These are my personal research and engineering contributions. For joint research or a software verification project, please contact [MIKOTO Co., Ltd.](https://mikoto-style.co.jp/en/), where I serve as representative director. [Company GitHub](https://github.com/mikoto0320)

I use AI tools to assist with implementation, experiments, analysis and writing.
