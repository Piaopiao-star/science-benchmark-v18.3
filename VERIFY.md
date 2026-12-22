# 来源、替换范围与校验

[返回操作说明](README.md)

## 三份清单分别核什么

| 校验对象 | 清单 | 用法 |
|---|---|---|
| 本仓库 | [CHECKSUMS.sha256](CHECKSUMS.sha256) | 在根目录核验，覆盖清单自身以外的发布文件 |
| 本仓库的作者副本 | [author/SHA256SUMS](author/SHA256SUMS) | 在 `author/` 内核验四件。清单自身 SHA-256 为 `684a08bd8bf1afb054ceaa89c8a2568a2701ef6f5e6d03a3f3e181062f711b27` |
| 初版作者实际输入 | [provenance/AUTHOR-INPUT.sha256](provenance/AUTHOR-INPUT.sha256) | 在原件目录核验四件。清单自身 SHA-256 为 `9997b7fbbf35a72739a5b631c2e83094e68fb05e005155fe597e9164625176c1` |

唯一工作流来源是 2026 年 12 月 16 日的 `science-benchmark-v18.3.zip`，SHA-256 为 `7968708b050d94ec50757531cea11d3ee7438a35d7678990597956e50be7d938`。已逐件核对原包两份清单中的四个摘要。初版作者目录中的 **SHA256SUMS 是 AUTHOR-INPUT.sha256 的逐字节副本**。原包根目录另有同名全档清单，覆盖历史材料，不能交给作者代替四件清单。

## 发布副本与原件差异

- `SKILL.md` 和 `references/contracts.md` 原字节保留。其中“版本边界”和“查旧锁”指向的旧版文档及历史复盘不随四件分发。这些历史链接在本仓库无目标。初版开发 A 所需的本地文件与章节均在四件内。外部文献和正式流程链接沿用原文，不作为本仓库校验依赖。
- `references/author-from-source.md` 第 7、16 行略去内部仓库链接、旧题内容和结果，第 18 行隐去示例编号。方法表和公开教学示例保留。
- `references/prompt-v18.3-20261216.md` 第 82 行仅隐去同一示例编号。以上删节使用 `〔…〕` 标记。其余文字未改。仅持有仓库可用脱敏副本复用流程，逐字复现需另持原包。

## 从原包还原四件原文

仅限持有原包的协调者在私有环境中核对。在仓库根目录把 `ORIG` 设为原包绝对路径，再执行下列命令。只取四件及作者清单，最后输出只读目录。该目录和摘要对应出题委托中的 `{AUTHOR_DIR}` 和 `{MANIFEST_SHA256}`。不要提交这个目录。

```sh
(
  set -eu
  umask 077
  test "$(shasum -a 256 "$ORIG" | cut -d ' ' -f 1)" = '7968708b050d94ec50757531cea11d3ee7438a35d7678990597956e50be7d938'
  dest=$(mktemp -d)
  mkdir "$dest/references"
  root='science-benchmark-three-step'
  unzip -p "$ORIG" "$root/AUTHOR-INPUT.sha256" > "$dest/SHA256SUMS"
  cmp provenance/AUTHOR-INPUT.sha256 "$dest/SHA256SUMS"
  for f in SKILL.md references/author-from-source.md references/contracts.md references/prompt-v18.3-20261216.md
  do
    unzip -p "$ORIG" "$root/$f" > "$dest/$f"
  done
  (cd "$dest" && shasum -a 256 -c SHA256SUMS && shasum -a 256 SHA256SUMS)
  chmod 400 "$dest/SHA256SUMS" "$dest/SKILL.md" "$dest"/references/*.md
  chmod 500 "$dest/references" "$dest"
  printf '%s\n' "$dest"
)
```

## 委托如何还原

仅用 `launch-record.zip` 的 `original/` 核对初版九份实发文本、`assignment-template.md`、`index.tsv` 与 `protocol.zh.md`。对每份文本分别核对原字节和归一化 SHA-256，再将原值填回发布模板并补回平台行，逐字节对照。复盘只取当时的观察口径。下表字母为历史委托角色，**B 在此表示开发 A 的答者**。

| 角色 | 原三份的差异及归一化方式 | 正文摘要 / 归一化摘要 / 回填原文 |
|---|---|---|
| A 出题 | 仅整段方向换成 `{TOPIC}` | 3/3 · 3/3 · 3/3 |
| B 盲解 | 公开包路径和摘要换为 `{ARCHIVE}`、`{SHA256}`，与英文模板逐字节相同 | 3/3 · 3/3 · 3/3 |
| V 评议 | 目录换为 `{TRANSFER}/`，五个摘要各换为 `{SHA256}` | 3/3 · 3/3 · 3/3 |

发布模板是纯文本，UTF-8、LF。为复用，出题与盲解正文另将工作环境换成 `{ENV}`，出题原件目录及清单摘要换成 `{AUTHOR_DIR}/` 与 `{MANIFEST_SHA256}`。评议的五个摘要按文件分别命名，顺序见[静态评议委托](templates/review.txt)。其余正文、标点和分段保持不变。以上替换后的模板有自己的发布摘要。

每份实发文本的末行由平台追加，未放入可复制正文。核对时在正文末尾的 LF 后紧接对应行，行末另有一个 LF。第一行用于出题，第二行由盲解和评议共用。`{ENV_ID}` 仅代指原平台环境标识，无需作为研究指令发送。

```text
Placement: {ENV} (environment {ENV_ID}), the user named it for this project.
Placement: {ENV} (environment {ENV_ID}), the established research environment for this project.
```

仓库不含实发记录、实际交接路径、题包、答卷、评议结果或运行轨迹。九份回填核验在发布前使用本地档案完成。发布清单只能校验仓库中的副本，无法单独证明历史运行配置、访问隔离或科学结论。
