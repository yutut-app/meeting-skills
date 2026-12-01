# meeting-skills

会議の記録に関するスキルを置くフォルダ。

## 入っているスキル

| スキル | 役割 |
|---|---|
| [minutes-craft](skills/minutes-craft/) | 打合せの文字起こし・メモから議事録を作る |

## 構成

| 置くもの | 場所 | 版管理 |
|---|---|---|
| スキル本体、雛形、判断の規約 | `skills/<name>/` | このリポジトリ |
| 改訂のための記録（台帳、壊れた入力、評価の問い） | `local/` | **手元だけ。**独立したリポジトリで remote を持たない |

`local/` は改訂する側が使うもので、スキルを使う側には要らない。
**このリポジトリからは外してある。**

**議事録や素材はここに置かない。** ここは手順を置く場所で、案件の記録を置く場所ではない。
案件の成果物の置き場所は `skills/minutes-craft/scripts/ws-path.sh` が返す。

## 使う前に

**出力先のパスは、スキルを使うときに手順1の決めごとの表で指定する。**
これがパスの唯一の出所で、スキル側には書かない。

### スクリプトは任意

`skills/minutes-craft/scripts/ws-path.sh` は、bash が動く環境でパスを
組み立てる補助。**必須ではない。** 使う場合だけ、根を指定しておく。

```bash
mkdir -p ~/.config/minutes-craft
echo "<作業スペースの根のパス>" > ~/.config/minutes-craft/ws-root
```

**bash が無い環境（Windows など）では使わない。** 決めごとのパスで進める。
**Windows での動作は未検証。**

## スキルの登録

### bash が動く環境

```bash
ln -s "$(pwd)/skills/minutes-craft" ~/.claude/skills/minutes-craft
```

### Windows

`skills\minutes-craft` を `%USERPROFILE%\.claude\skills\minutes-craft` に
**コピーする。** シンボリックリンクは使わない。

**取り込み直すときは、コピー先を消してから入れ替える。**
上書きだけだと、消したファイルが残る。

## 改訂

`skill-builder` スキルを使う。このフォルダのスキルを直接書き換えない。

**改訂のための記録（`local/`）はこのリポジトリに入っていない。**
クローンした環境では、スキルの改善プロトコルは何もしない（規定どおり）。
指摘は、改訂する側に渡す。
