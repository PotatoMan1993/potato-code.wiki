> 一次把 Git 的"对象模型"讲透：提交时到底存了什么、回退时到底取的是什么、`.git/objects` 里那些奇怪的文件是什么、多个 worktree 共享什么又隔离什么、什么时候才会触发 merge 和冲突。

---

## 一、先把名词定义清楚

| 名词 | 含义 |
|---|---|
| **Commit SHA** | 每次提交生成的一个 40 位十六进制哈希，是这次快照的唯一 ID |
| **HEAD** | 一个指针文件（`.git/HEAD`），记录当前工作区指向哪里。内容是 `ref: refs/heads/main`（分支模式）或直接是一个 commit SHA（分离头指针模式） |
| **refs** | 引用，`refs/heads/xxx` 就是分支。**分支本质上就是一个内容为单行 commit SHA 的文本文件** |
| **blob** | Git 对象的一种，存**文件内容**（不带文件名） |
| **tree** | Git 对象的一种，存**目录快照**：文件名 → blob/子 tree 的 SHA |
| **commit** | Git 对象的一种，存"根 tree 的 SHA + 父 commit + 作者 + 时间 + 提交说明" |
| **Worktree** | Git 的一个工作目录。默认一个仓库一个 worktree，`git worktree` 可以让同一个仓库挂载多个独立工作目录 |
| **gitdir 指针文件** | worktree 目录里那个名为 `.git` 的**文件**（不是文件夹），内容是一行 `gitdir: /xxx/.git/worktrees/<name>` |
| **slug** | 业务侧标识串，比如 `team-refactor/alice`，用来映射成分支名/目录名 |

一句话先记住整个模型：

> **Git 的版本管理 = 一组不可变对象（blob / tree / commit）+ 一组会移动的指针（分支、HEAD）。**

---

## 二、Git 到底怎么存版本：快照，而不是 diff

Git 和 SVN 最本质的差别在这里：**SVN 存增量补丁，Git 存完整快照。**

### 2.1 一次 commit 发生的四件事

假设仓库里只有一个 `A.txt`，内容 `v1`，执行 `git add . && git commit`：

1. **生成 blob**：把 `v1` 这段内容做 SHA-1，得到 blob1，写入 `.git/objects/`。blob 里只有内容，没有文件名。
2. **生成 tree**：生成一个根 tree 对象，里面一条记录：`A.txt → blob1`。
3. **生成 commit**：生成 commit 对象，指向上面的 tree，没有 parent。
4. **移动指针**：`refs/heads/main` 这个文件写入 commit 的 SHA；`HEAD` 内容为 `ref: refs/heads/main`。

第 3 步里，commit 对象解压后的原始文本长这样：

```
tree 2566269d4a6ab14d8a27b77377c20302da0339
parent fe21e7388d00580d248f6ecb63c191b06e6d6b
author zhangsan <zhangsan@example.com> 1731740162 +0800
committer zhangsan <zhangsan@example.com> 1731740162 +0800

fix: 调整 A 的返回值
```

> **commit 是怎么指向 tree 的？**
> 不是"指针文件"，而是 commit 对象内部**直接写了一行 `tree <40位SHA>`**。Git 靠这个 SHA 到对象库里查对应的 tree 对象。
> `parent` 也是一行 SHA，用来串起提交历史；merge 提交会有多个 `parent` 行。
> 最后把上面这段整文本（含 `tree` 行）再算一次 SHA-1，得到的就是这个 commit 自己的 ID。

### 2.2 再提交一次（A 从 v1 改成 v2）

对象关系变成：

```
commit1 ──> tree1 ──> A.txt ──> blob1 (v1)
   ▲
   │ parent
commit2 ──> tree2 ──> A.txt ──> blob2 (v2)
```

- `blob1` 和 `blob2` 是**两个独立的、各自存全量内容**的对象，同时在对象库里，谁也不覆盖谁。
- `tree1`、`tree2` 也是两个独立对象。
- 只有 `refs/heads/main` 被改写成了 commit2 的 SHA。

**"分支"就是那个不断往前挪的指针。**所以 `git log` 能看到历史，靠的是 commit 里的 `parent` 链。

### 2.3 一个高频误区：新的 tree 是"变更清单"吗？

**不是。新的根 tree 是完整的目录快照，包含当前目录下所有文件；只是没变的文件直接复用旧的 blob SHA。**

多文件举例，仓库有 `A.txt`、`B.txt`：

```
commit1
  tree1:
    A.txt -> blobA1   (v1)
    B.txt -> blobB1   (v1)

# 只修改 A.txt，B 不动，然后 commit
commit2
  tree2:                       ← 全新的 tree 对象，但依然是完整快照
    A.txt -> blobA2   (v2)     ← 内容变了，指向新 blob
    B.txt -> blobB1   (v1)     ← 内容没变，直接复用旧 blob 的 SHA
```

由此得到三个结论：

1. **只有内容真正变了的文件，才会新增 blob**；没变的文件不重复存。
2. 只要目录里任意一个文件变了，就必须生成新 tree；如果是子目录里的文件变了，会**链式向上**生成新子 tree，直到根 tree：
   ```
   src/A.txt 改变 → 新 blob → 新 src 子 tree → 新根 tree
   ```
3. blob 是按**内容**哈希的：两个内容完全相同的文件（或同一个文件的两次相同内容）SHA 相同，对象库里只存一份，自动复用。所以"改回原样"再提交，指向的还是原来那个 blob。

---

## 三、回退版本时，Git 是怎么把旧内容拿回来的？

### 3.1 旧内容存在哪

> **文件的每一个历史版本，都是一个独立 blob，永久躺在 `.git/objects/` 里。**

哪怕后面又改了 v3、v4，blob1、blob2 都不会消失——它们被历史 commit 的 tree 引用着。只有变成"悬空对象"（没有任何 commit / tree 引用）且执行了 `git gc`，才会被真正清理。

以 blob1 的 SHA `ff5d1b577ec97822836c4b8acb7857b366b4ef99` 为例，它在磁盘上的位置是：

```
.git/objects/ff/5d1b577ec97822836c4b8acb7857b366b4ef99
```

也就是：**前 2 位十六进制做目录名，后 38 位做文件名，文件内容是 zlib 压缩后的对象数据。**

### 3.2 恢复链路（以单独恢复一个文件为例）

```bash
# 老写法
git checkout <commit1-sha> -- A.txt
# 新写法（Git 2.23+）
git restore --source=<commit1-sha> A.txt
```

底层走的是这条链：

```
目标 commit1
   ↓ 读 commit 对象里的 "tree <sha>" 行
tree1 对象
   ↓ 在 tree 里按文件名查找条目 "A.txt"
blob1 的 SHA
   ↓ 到 .git/objects 读 blob1 并解压
"v1" 完整内容
   ↓ 写入
工作区 A.txt
```

> **不是拿 v2 反向打补丁得到 v1，而是直接读出 v1 当时存好的那份完整 blob。**
> 如果回退的是整个分支（`git reset --hard` / 检出旧 commit），逻辑一样，只是遍历目标 tree 里的所有条目，对工作区做增/改/删的落地。

### 3.3 自己动手验证（三步就能看到真相）

```bash
mkdir demo && cd demo && git init

echo "v1" > A.txt
git add . && git commit -m "commit1 A=v1"

echo "v2" > A.txt
git add . && git commit -m "commit2 A=v2"

git log --oneline
# abc1234 commit2 A=v2
# def5678 commit1 A=v1

# 1. 看 commit 里的 tree 行
git cat-file -p def5678        # 第一行就是 tree <sha>

# 2. 看 tree 内容（会列出该目录快照下所有文件，不是只列改动文件）
git cat-file -p <tree-sha>

# 3. 看某个 blob 的内容 / 类型
git cat-file -p <blob-sha>     # 直接打印文件原文
git cat-file -t <blob-sha>     # blob / tree / commit / tag
```

---

## 四、`.git` 目录和 `.git/objects` 里那些东西是什么

一个典型的 `.git` 目录：

```
.git/
├── HEAD              # 当前分支/提交指针，内容是 "ref: refs/heads/main"
├── config            # 仓库配置
├── index             # 暂存区（二进制），不是 blob！
├── objects/          # ★ 所有 blob / tree / commit / tag 都在这里
│   ├── 00/ ~ ff/     # 松散对象（loose object）
│   └── pack/         # git gc 之后打包成的 .pack + .idx
├── refs/
│   ├── heads/        # 分支：每个文件一行 commit SHA
│   └── tags/         # 标签
├── logs/             # reflog 操作日志（HEAD 变动历史）
├── hooks/            # 钩子脚本
├── FETCH_HEAD        # 最近一次 fetch 拿到的远端 commit
└── ORIG_HEAD         # reset / merge 之前的 HEAD 位置
```

### 4.1 `ff` 这个文件夹名字是什么意思？

就是**某个对象 40 位 SHA 的前 2 位十六进制字符**。

- 完整对象 ID：`ff5d1b577ec97822836c4b8acb7857b366b4ef99`
- 目录：`objects/ff/`
- 文件名：`5d1b577ec97822836c4b8acb7857b366b4ef99`

**为什么要这么拆？** 单个目录塞几万、几十万个文件时文件系统性能会明显下降。取前两位当目录，最多 256 个子目录（`00`~`ff`），把对象均匀打散，查找和写入都更快。这是 Git 的"哈希分片"存储。

### 4.2 `ff/` 里面的文件是什么类型？

里面混着 **blob、tree、commit、tag 四种对象**，都是 zlib 压缩后的二进制，用记事本打不开。判断类型只能靠命令：

```bash
git cat-file -t ff5d1b577ec97822836c4b8acb7857b366b4ef99   # 输出 blob
git cat-file -p ff5d1b577ec97822836c4b8acb7857b366b4ef99   # 输出内容
```

`git gc` 之后，大量松散对象会合并进 `objects/pack/*.pack`，用 `*.idx` 建索引，此时 `ff/` 下那些独立文件会大批消失——**但对象本身没丢，只是换了一种存储形态。**

### 4.3 三个最容易混的东西

| 位置 | 里面是什么 | 存对象吗 |
|---|---|---|
| `.git/objects` | blob、tree、commit、tag | ✅ 唯一存放位置 |
| `.git/index` | 暂存区：记录"哪些文件、指向哪个 blob、准备提交" | ❌ 不是 Git 对象 |
| `.git/HEAD` / `.git/refs` | 引用：只记录 SHA 地址 | ❌ 不是对象，只是指针 |

---

## 五、多 worktree：对象归谁？隔离了什么？

### 5.1 worktree 目录里的 `.git` 是"文件"不是"文件夹"

```bash
git worktree add ../wt-alice
```

创建后，`wt-alice/` 里面**没有完整的 `.git` 文件夹**，只有一个名为 `.git` 的**文本文件**：

```
gitdir: /repo/.git/worktrees/wt-alice
```

这个文件就是指针，指向主仓库内部为该 worktree 单独开的元数据目录。所以：

> **`readWorktreeHeadSha()` 这类优化，本质就是：读 worktree 的 `.git` 文件拿到 gitdir → 读 gitdir 下的 `HEAD` → 若是 `ref: refs/heads/x` 则继续读 `refs/heads/x` 拿到 commit SHA。全程几次小文件 IO，不启动 git 子进程、不做文件检出。**

### 5.2 在 worktree 里改文件，新 blob 存哪？

**存主仓库的 `.git/objects`，不会存到 worktree 目录里。**

对比一下各自的内容：

| 位置 | 内容 | 存 blob/tree/commit 吗 |
|---|---|---|
| 主仓库 `.git/objects` | 全部对象库 | ✅ 唯一位置，所有 worktree 共享 |
| 主仓库 `.git/worktrees/wt-alice/` | 该 worktree 的 `HEAD`、`index`、`locked`、私有 refs | ❌ 不存任何对象 |
| `wt-alice/.git`（文件） | 一行 `gitdir: ...` | ❌ 纯指针文本 |

所以 worktree 的设计是：**对象库共享，只隔离「工作区 + 暂存区 index + HEAD」**。

好处很直接：

- 多个 worktree 不会重复存文件快照，省磁盘；
- 每个 worktree 有独立的 `index`，可以同时暂存不同的东西，互不打架；
- 切分支不需要 `git checkout` 整体覆盖工作区——每个 worktree 本来就绑在自己的目录里。

这也是为什么"一个仓库不能同时检出两个分支"这个老限制，用 worktree 就绕过去了。

### 5.3 一个必须知道的限制

**同一个分支不能被两个 worktree 同时检出**，Git 会直接报错（除非 `--force`）。这正是很多 Agent 方案给每个 worktree 独立命名分支（如 `worktree-team-refactor+alice`）的原因：既避免冲突，也方便一眼识别这类分支。

---

## 六、两个 worktree 从同一个 commit 分叉，什么时候 merge？冲突要手动解吗？

### 6.1 结论：不会自动 merge

```
                commit-0  (A.txt = v0)
               /                    \
   commit-a1 (A=v1)           commit-b1 (A=v2)
   feature-alice              feature-bob
```

两个 worktree 各自绑一个分支、各自改 A、各自 commit。此时 Git 只是**安安静静保存了两条独立的提交链**，什么都不会自动做。

> merge 是**显式命令**，只有你执行 `git merge <目标分支>` 才会启动合并算法。
> 而且合并的主体是**分支**，不是 worktree——worktree 只是打开某个分支的窗口。你在哪个 worktree 里执行 merge 都一样，效果等价于在主工作区执行。

### 6.2 merge 内部做了什么

1. 找到两个分支的**最近公共祖先**（这里是 `commit-0`）；
2. 对比 `祖先 → 当前分支`、`祖先 → 被合并分支` 的改动（三方合并：base / ours / theirs）；
3. 同一文件的同一区域双方都改了 → **自动合并失败，标记冲突**；
4. 不同文件或不同区域 → Git 通常能自动合掉，直接生成一个 merge commit。

两种特殊情况：

- **Fast-forward**：当前分支自公共祖先之后没有新提交，Git 只把指针挪过去，不产生 merge commit，也不会有冲突；
- **分叉后的三方合并**：才会真正"合"，才可能冲突。

### 6.3 冲突之后必须人工处理

冲突时文件里会被写入标记：

```
<<<<<<< HEAD
v1（当前分支 feature-alice 的内容）
=======
v2（被合并分支 feature-bob 的内容）
>>>>>>> feature-bob
```

处理流程：

```bash
# 1. 手动编辑文件，改成最终想要的内容，删掉冲突标记
# 2. 标记为已解决
git add A.txt
# 3. 完成合并
git commit            # merge 冲突解决后的提交
# 或者放弃这次合并，回到 merge 之前
git merge --abort
```

Git 不会替你选版本。也有"强制选择"的策略，但那是**强行指定**，不是智能合并，Agent 场景慎用：

```bash
git merge -X ours feature-bob      # 冲突处全用当前分支版本
git merge -X theirs feature-bob    # 冲突处全用被合并分支版本
```

另外，`git pull` = `git fetch` + `git merge`，所以 pull 完全可能触发同样的冲突流程。

---

## 七、把整条链路串起来

```
工作区文件
   │ git add
   ▼
.git/index（暂存区，记录 文件 → blob SHA）
   │ 生成 blob
   ▼
.git/objects/xx/xxxx...   （blob：文件全量内容，zlib 压缩）
   │ git commit
   ▼
tree 对象（目录快照：文件名 → blob / 子 tree）
   ▼
commit 对象（第一行 tree <sha>，parent <sha>，作者/时间/说明）
   ▼
refs/heads/main 文件（一行 commit SHA）
   ▼
.git/HEAD（ref: refs/heads/main）
```

**记住四句话：**

1. blob 存内容，tree 存目录结构，commit 存"这一次快照是谁、上一版是谁"；
2. tree 永远是**完整快照**，不是变更清单；只有内容真变的文件才新增 blob；
3. 回退就是 `commit → tree → blob` 一路查表取值，**不是反向应用 diff**；
4. worktree 共享同一套对象库，只隔离工作区、index 和 HEAD；merge 是显式动作，冲突必须人工解决。

---

## 附：常用排错 / 验证命令速查

```bash
git cat-file -t <sha>          # 看对象类型
git cat-file -p <sha>          # 看对象内容（commit/tree/blob 通用）
git rev-parse HEAD             # 当前 HEAD 的 commit SHA
git rev-parse HEAD^{tree}      # 当前 commit 的根 tree SHA
git ls-tree <tree-sha>         # 列 tree 下的条目（文件名 + 对象 SHA）
git ls-tree -r <tree-sha>      # 递归列全部文件
git fsck --lost-found          # 找出悬空对象
git count-objects -v           # 看松散对象 / pack 数量
git worktree list              # 列出所有 worktree 及其分支
git worktree prune             # 清理已失效的 worktree 元数据
```