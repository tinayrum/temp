# Docker 運用

Docker のイメージとビルドキャッシュは、放っておくと数百 GB まで溜まる。
特に Windows + WSL2 では、WSL2 の仮想ディスク（`ext4.vhdx`）が中でファイルを消しても縮まないため、
ローカル PC のディスクを圧迫する。

このページでは「**キャッシュなしでビルドし、使い終わったら消す**」を基本の運用として、その手順を定める。

## 方針

| 項目 | ルール |
| :--- | :--- |
| ビルド | キャッシュを使わない（`--no-cache --pull`）。毎回ベースイメージから作り直す |
| 実行 | コンテナは使い捨て（`--rm`）。停止したコンテナを残さない |
| タグ | 増やさない。試すたびに新しいタグを作らず、同じタグ（例 `:dev`）を上書きする |
| 版の保存 | 残す必要がある版はレジストリに push する。ローカルには残さない |
| データ | 残したいデータは名前付きボリュームに置かない。bind mount でリポジトリ内の決まったフォルダに置く |
| 掃除 | 作業の区切りで、その作業で作ったイメージを消す |

ビルドは毎回遅くなるが、「前のキャッシュが残っていたから動いた」という再現性の問題も防げる。

## 日々の手順

### ビルドと実行（docker）

```bash
docker build --no-cache --pull -t <name>:dev .
docker run --rm -it -v "$(pwd)/data:/data" <name>:dev
```

### ビルドと実行（docker compose）

```bash
docker compose build --no-cache --pull
docker compose up
```

終わったら、コンテナ・ネットワーク・compose がビルドしたイメージをまとめて消す。

```bash
docker compose down --rmi local --remove-orphans
```

!!! note "`--volumes` は付けない"
    `docker compose down --volumes` は名前付きボリュームも消す。
    データを bind mount に置いていれば不要。付ける場合は中のデータが消えてよいか確認する。

## 作業の区切りでの掃除

1. 使用量を確認する。

    ```bash
    docker system df
    ```

2. その作業で作ったイメージを消す。

    ```bash
    docker rmi <name>:dev
    ```

3. 溜まっている場合は、まとめて消す。**他の作業のイメージも消えるため、実行前に確認する。**

    ```bash
    docker image prune -af      # 使われていないイメージをすべて削除
    docker builder prune -af    # ビルドキャッシュをすべて削除
    docker network prune -f
    ```

4. ボリュームを消す場合は、中のデータが消えて戻せないことを確認してから実行する。

    ```bash
    docker volume prune -af
    ```

!!! warning "`docker system prune --volumes` では名前付きボリュームは消えない"
    Docker 23 以降、`docker system prune --volumes` が消すのは名前のないボリュームだけ。
    名前付きボリュームまで消すには `docker volume prune -af` を使う。

## ディスクがひっ迫したとき

```mermaid
flowchart LR
    A[docker system df で確認] --> B[イメージ・キャッシュを削除]
    B --> C{Windows + WSL2?}
    C -- いいえ --> E[完了]
    C -- はい --> D[fstrim → wsl --shutdown → 仮想ディスクを圧縮]
    D --> E
```

### Ubuntu（開発 VM など）

上の「作業の区切りでの掃除」を行えば、ディスクの空きはそのまま戻る。

```bash
df -h /
```

### Windows + WSL2

WSL2 の中で消しても、Windows 側の仮想ディスク（`ext4.vhdx`）は小さくならない。
次の手順で圧縮する。

1. どこが容量を使っているか確認する（PowerShell）。

    ```powershell
    Get-ChildItem "$env:LOCALAPPDATA\wsl\*\ext4.vhdx", "$env:LOCALAPPDATA\Packages\*\LocalState\ext4.vhdx" -ErrorAction SilentlyContinue |
      Select-Object FullName, @{n='GB';e={[math]::Round($_.Length/1GB,1)}}
    ```

    仮想ディスクとディストリビューションの対応は次で確認できる。

    ```powershell
    Get-ChildItem HKCU:\Software\Microsoft\Windows\CurrentVersion\Lxss |
      ForEach-Object { $p = Get-ItemProperty $_.PSPath; "{0}  {1}" -f $p.DistributionName, $p.BasePath }
    ```

2. WSL の中で Docker を掃除する（上の「作業の区切りでの掃除」）。

3. 空き領域を解放する。ディストリビューションごとに実行する（PowerShell）。

    ```powershell
    wsl -d <Distro> -u root -- fstrim -v /
    ```

4. WSL を止める。WSL で動いているもの（VS Code のリモート接続、Docker など）はすべて止まる。

    ```powershell
    wsl --shutdown
    ```

5. diskpart のスクリプトを作る。`compact.txt` として保存し、仮想ディスクの数だけ 4 行を繰り返す。

    ```text
    select vdisk file="<ext4.vhdx のフルパス>"
    attach vdisk readonly
    compact vdisk
    detach vdisk
    exit
    ```

6. 管理者権限で diskpart を実行する（UAC の確認が出る）。数百 GB のディスクでは数十分かかる。
   終わるまで WSL を起動しない。

    ```powershell
    Start-Process diskpart -Verb RunAs -Wait -ArgumentList '/s "<compact.txt のフルパス>"'
    ```

7. 仮想ディスクのサイズとドライブの空きを確認する。

    ```powershell
    Get-PSDrive C
    ```

!!! note "sparse 設定は使わない"
    `wsl --manage <Distro> --set-sparse true` で仮想ディスクを自動で縮ませる設定もあるが、
    WSL はデータ破損の恐れがあるとして既定で無効にしている（`--allow-unsafe` が必要）。
    この運用では使わず、上の手順で圧縮する。

## エージェント（Claude Code など）が守ること

- ビルドは `--no-cache --pull`、実行は `--rm` を付ける。
- 作業で作ったイメージは、作業の区切りで消す。
- `docker image prune` / `docker builder prune` / `docker volume prune` など、まとめて消すコマンドは
  実行前に選択肢方式で確認を取る（ファイルの削除と同じ扱い）。
- 仮想ディスクの圧縮は管理者権限が必要なため、エージェントは手順とコマンドを提示し、実行は人間が行う。
