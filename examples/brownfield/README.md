# Brownfield reference project

このディレクトリは、別リポジトリへDATを導入するための最小Reference Exampleです。

```text
.dat/
├── project.yaml
├── evidence.yaml
├── policy.yaml
├── runtimes.yaml
└── dat.lock.yaml
```

現在のexampleは `A3-recommend` を想定しています。

`runtimes.yaml` のRuntime設定ファイルは説明用のため、実ファイルが存在しない場合validatorはwarningを出します。外部Projectでは実際の設定ファイルへ置き換えてください。

`dat.lock.yaml` はexampleの追従性を優先して `floating` ですが、実ProjectのCIではcommit SHAまたはtagへのpinを推奨します。

## English

This example uses `A3-recommend` in [.dat/policy.yaml](.dat/policy.yaml). The paths in [.dat/runtimes.yaml](.dat/runtimes.yaml) illustrate how to connect a runtime to its configuration. The validator warns if those files are missing. Point each entry at the corresponding file in your project.

The sample uses `pinMode: floating` in [.dat/dat.lock.yaml](.dat/dat.lock.yaml) so it can follow changes to DAT. For reproducible CI in your own project, pin DAT to a commit SHA or tag and check out that same revision.
