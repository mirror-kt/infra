# infra

`mirror-kt.dev` のインフラを [OpenTofu](https://opentofu.org/) で管理するリポジトリです。
現在は Cloudflare の DNS レコードを管理しています。

## 構成

| パス | 内容 |
| --- | --- |
| [`terraform/main.tf`](terraform/main.tf) | provider の設定と共通の値 |
| [`terraform/cloudflare_dns_records.tf`](terraform/cloudflare_dns_records.tf) | DNS レコード |
| [`terraform/.terraform.lock.hcl`](terraform/.terraform.lock.hcl) | provider のバージョンとハッシュ |
| [`.github/renovate.json`](.github/renovate.json) | Renovate の設定 |

## 変更の流れ

1. `terraform/` 以下を編集し、下記のコマンドで確認する
2. PR を作成する
3. [Spacelift](https://mirror-kt.app.spacelift.io/stack/infra) のチェック `spacelift/infra` で、plan の結果が意図どおりか確認してからマージする

## ローカルでの確認

OpenTofu が必要です。以下のコマンドに Cloudflare の API トークンは要りません。

```bash
cd terraform
tofu init -backend=false -lockfile=readonly
tofu fmt -check
tofu validate
```

> [!WARNING]
> state は Spacelift 側にあり、このリポジトリには backend の設定がありません。
> ローカルで `tofu plan` を実行すると既存のレコードも新規作成として表示されるため、`tofu apply` は実行しないでください。

## provider の更新

lock ファイルには、macOS（arm64）と Linux（amd64 / arm64）のハッシュを記録しています。
手動で更新するときは、次のコマンドを実行して `.terraform.lock.hcl` をコミットします。

```bash
cd terraform
tofu init -backend=false -upgrade
tofu providers lock \
  -platform=darwin_arm64 \
  -platform=linux_amd64 \
  -platform=linux_arm64
```
