# Experiment run examples

このディレクトリのTrace/EvaluationはSchemaと集計Harnessの動作確認用fixtureです。

**実際のDAT実験結果ではありません。** 数値を性能比較や研究上のEvidenceとして利用しないでください。

各行で、まず Trace で実行の流れを確認し、次に同じ実行の Evaluation で評価項目を確認します。

| 構成 / Condition | Trace | Evaluation |
| --- | --- | --- |
| T0 | [T0-trace.yaml](T0-trace.yaml) | [T0-evaluation.yaml](T0-evaluation.yaml) |
| T1 | [T1-trace.yaml](T1-trace.yaml) | [T1-evaluation.yaml](T1-evaluation.yaml) |

Read each trace alongside the evaluation in the same row. These files are test fixtures for the schema and aggregation tools. They contain no measured experiment results and cannot support performance comparisons.
