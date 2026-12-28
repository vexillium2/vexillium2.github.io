# CSC5041 数据库导论 — 期末复习速查手册（中文双语版）

> **说明**：本手册完整翻译了课程官方发布的 [`Quiz_1_Revision_Sheet(1).pdf`](./Quiz_1_Revision_Sheet(1).pdf) 与 [`Quiz_2_Revision_Sheet.pdf`](./Quiz_2_Revision_Sheet.pdf)，保留所有英文核心术语（方便对照全英文考卷）；并依据 Weeks 12–13 课件（`Trans1.pptx`、`Tans2.pptx`）、Assignment 2 与 2025–2026 期末真题，补充了官方未单独出表但期末占比高达 22% 的 **第三部分：事务管理与故障恢复**。

---

## 第一部分：Quiz 1 Revision Sheet（Weeks 1–4 完整翻译）

### 1. 数据库系统与三级模式架构（Database systems and the three-schema architecture）

#### 数据库方法（The database approach）
- **DBMS（数据库管理系统）**：同时存储数据及其描述信息（**元数据 metadata**），控制访问权限与数据完整性，并向用户隐藏数据的物理存储方式。
- **模式（schema） vs 实例（instance）**：
  - `schema` = 对数据结构的描述（很少变化）；
  - `instance` = 某一时刻数据库中实际存储的数据（频繁变化）。

#### 三级模式架构（Three-schema / three-level architecture）
- **外模式（external level）**：特定用户群体被允许看到的视图（views）。
- **概念模式（conceptual level）**：整个数据库的逻辑描述，包括实体、属性、域（domains）和完整性规则。
- **内模式（internal level）**：数据的物理存储方式，包括文件、访问路径（access paths）和索引（indexes）。
- **两层映射（the two mappings）**：外模式/概念模式映射（external/conceptual）与概念模式/内模式映射（conceptual/internal）。

#### 数据独立性（Data independence）
- **逻辑数据独立性（logical）**：修改概念模式时，无需被迫修改应用程序（外模式视图将其屏蔽）。
- **物理数据独立性（physical）**：修改内模式（如更换磁盘、移动文件、重建索引）时，概念模式和应用程序均不受影响。

---

### 2. 概念设计：ER 模型（Conceptual design: the ER model）

#### 基本构件（Building blocks）
- **实体型（entity type）**：一类相同性质对象的集合（用**矩形**表示）；一个**实体实例（instance）**是该类中的单个对象。
- **属性（attribute）**：实体或联系的特征（用**椭圆**表示）。
- **联系型（relationship type）**：实体型之间的关联（用**菱形**表示）。

#### 属性与键的分类（Kinds of attribute and of key）
- **属性类型**：
  - **简单/原子属性（simple / atomic）**：不可再分；
  - **复合属性（composite）**：由子部分组成（例如 `address = street, city`）；
  - **多值属性（multivalued）**：取值为一个集合（如多个电话号码）；
  - **派生属性（derived）**：可由其他属性计算得出（例如由出生日期算出 `age`）。
- **键的层次**：**超键（superkey**，能唯一确定一个元组） $\supset$ **候选键（candidate key**，极小超键） $\supset$ **主键（primary key**，被选中的那个候选键）。
- **部分键（partial key）**：在同一个属主实体（owner）内部唯一标识弱实体实例的属性。

#### 每个联系必须确定的三件事（Three things to determine for every relationship）
- **度（degree）**：参与联系的实体型数量——一元/递归（unary / recursive）、二元（binary）、三元（ternary）。
- **基数比（cardinality ratio）**：`1:1`、`1:N`、`M:N`，标注在联系旁，每个参与侧写一个符号。
- **参与约束（participation）**：**全参与（total**，每个实例都必须参与，**双实线**）或 **部分参与（partial**，**单实线**）。

#### 弱实体（Weak entity）
- 没有独立的主键；必须通过**标识性联系（identifying relationship）**依赖**属主实体（owner）**来唯一标识；其部分键仅在单个属主内部唯一。

#### 图示规范（Notation，严格遵循课件）
| 概念 | 图形符号 |
|---|---|
| 强实体 / 弱实体 | 单线矩形（rectangle） / 双线矩形（double rectangle） |
| 普通联系 / 标识性联系 | 单线菱形（diamond） / 双线菱形（double diamond） |
| 普通属性 / 多值属性 / 派生属性 | 单线椭圆 / 双线椭圆 / 虚线椭圆（不存储） |
| 主键 / 部分键 | 实线下划线（underline） / 虚线下划线（dashed underline） |
| 全参与 / 部分参与 | 双线连接实体（double line） / 单线连接实体 |

---

### 3. 关系模型与 ER → 关系模式映射（The relational model and ER → relational mapping）

#### 关系模型（Relational model）
- **关系（relation）**是定义在一组固定属性上的**元组集合（set of tuples）**；属性值必须是原子的（atomic），且元组的顺序无关紧要。

#### 四大完整性约束（Four integrity constraints）
1. **域约束（domain）**：每个属性值必须来自对应属性的域。
2. **键约束（key）**：候选键最多唯一标识一个元组（值不可重复）。
3. **实体完整性（entity integrity）**：主键绝不能为 `NULL`。
4. **参照完整性（referential integrity）**：外键要么匹配被参照表中的一个已有键值，要么整体为 `NULL`。

#### ER → 关系映射规则（Mapping rules）
| ER 元素 | 映射规则 |
|---|---|
| **强实体（strong entity）** | 建一张表；实体键 → 主键。 |
| **复合属性（composite attribute）** | 展平（flatten）为其所有简单子属性。 |
| **多值属性（multivalued attribute）** | 单独建一张表：**属主主键 + 该属性**共同组成复合主键（属主主键同时为外键）。 |
| **弱实体（weak entity）** | 单独建一张表：**属主主键 + 部分键 = 主键**；属主主键同时作为外键。 |
| **1:1 联系** | 在其中一侧加入**唯一外键（unique FK）**（优先放在**全参与**那一侧），也可单独建表；联系属性跟过去。 |
| **1:N 联系** | 把“1”侧的主键放到“N（多）”侧作为外键（联系属性也放“多”侧）。 |
| **M:N 联系** | 单独建一张新表：主键为**双方主键的组合**（各自为外键），并包含联系自身的所有属性。 |
| **n 元联系（n-ary）** | 单独建一张新表包含所有参与方的主键；**主键 = 所有基数为 N 的参与方主键的组合**，基数为 1 的参与方主键**只作外键、不进主键**。 |
| **派生属性（derived attribute）** | **永不存储（never stored）**，映射时直接省略。 |

---

### 4. 关系代数（Relational algebra）

#### 核心算子（Operators）
- **选择（selection）** $\sigma_{\text{cond}}(R)$：保留满足条件 `cond` 的元组。
- **投影（projection）** $\pi_{A,B}(R)$：保留列出的属性，**自动去重**。
- **重命名（rename）** $\rho_S(R)$：重命名关系（或其属性）。
- **笛卡尔积与集合运算**：$R \times S$；$R \cup S$、$R \cap S$、$R - S$（要求操作数**并相容 union-compatible**）。
- **连接与除**：$\theta$-连接 $R \bowtie_{\text{cond}} S$；自然连接 $R \bowtie S$；除运算 $R \div S$。
- **聚集（aggregation）** $\gamma_{\text{grp};\text{agg}}(R)$：分组 + `count`、`sum`、`avg`、`min`、`max`。

#### 必背高频查询套路（Patterns worth remembering）
- **“所有 / 每一个 / 两者都”（all / every / both）** → **除运算（division）**：先构造二元配对表，除以目标集合，再投影。
- **“没有 / 从未 / 不含”（none / never / no）** → **集合差（set difference $R - S$）**。（包括“只卖过价格 > 1000 的商品” = 卖过商品的人 $-$ 卖过价格 $\le 1000$ 的人！）
- **“不止一个 / 至少两个 / 比较同表两行”（more than one / comparing two rows）** → 用 $\rho$ 把关系**重命名两次**，按 $\neq$ 条件自连接。
- **“最大 / 最多”（largest / most）** → 先用聚集求出极值，再与原结果连接/比较。
- **“有多少个”（how many）** → 必须用聚集函数 `count(distinct ...)`，绝不能只用投影。

#### 常见扣分坑（Easy mistakes）
- $\pi$ 会**自动去重**，因此不能直接用来计数，也不能在求“允许重复计数的平均值（如多次出行平均年龄）”之前提前投影掉主键！
- “below 100（低于 100）”是严格小于：用 `<`，不是 `<=`。
- **必须用主键/外键做连接（join on keys）**，绝不能用 `nickname`、`storeName`、`title`、`salesName` 等非键属性做连接或去重依据；同时要留意连接会**倍增行数**，统计时务必确认计数对象。

---

## 第二部分：Quiz 2 Revision Sheet（Weeks 7–11 完整翻译）

### 1. 函数依赖与键（Functional dependencies and keys）

#### 什么是函数依赖（What an FD is）
- $\alpha \to \beta$ 在关系 $R$ 上成立，当且仅当对 $R$ 中任意两行元组，$t_1[\alpha] = t_2[\alpha] \implies t_1[\beta] = t_2[\beta]$。其中 $\alpha$ 称为**决定因素（determinant）**，$\beta$ 称为**被决定属性（dependent）**。
- FD 是对**所有合法实例**成立的语义约束（由属性含义决定）。**单个具体实例只能证伪（disprove）一个 FD，永远无法证明它成立**（当前表里满足可能只是巧合）。
- **平凡函数依赖（Trivial FDs）**：$X \to X$、$XY \to X$（即右侧是左侧的子集，$\text{RHS} \subseteq \text{LHS}$）。

#### Armstrong 公理与导出规则（Armstrong's axioms and derived rules）
- **三条公理**：
  - 自反律（Reflexivity）：$\beta \subseteq \alpha \implies \alpha \to \beta$
  - 增广律（Augmentation）：$\alpha \to \beta \models \gamma\alpha \to \gamma\beta$
  - 传递律（Transitivity）：$\alpha \to \beta,\ \beta \to \gamma \models \alpha \to \gamma$
- **导出规则**：
  - 合并律（Additivity）：$X \to Y,\ X \to Z \models X \to YZ$
  - 分解律（Projectivity）：$X \to YZ \models X \to Y,\ X \to Z$
  - 伪传递律（Pseudo-transitivity）：$X \to Y,\ YZ \to W \models XZ \to W$
- 计算 $F^+$ 是指数级的：判断 $X \to Y$ 是否被 $F$ 逻辑蕴含，**改求属性闭包 $X^+$** 即可。

#### 属性闭包与候选键（Attribute closure and keys）
- **闭包算法（Closure algorithm）**：初始化 $X^+ = X$；不断扫描 $F$，只要有 $\alpha \to \beta \in F$ 且 $\alpha \subseteq X^+$，就把 $\beta$ 加入 $X^+$；直到某一轮没有新属性加入为止。此时 $X \to Y \iff Y \subseteq X^+$。
- **超键与候选键**：$K$ 是超键 $\iff K^+ = R$；**候选键（candidate key）**是**极小超键**（任意真子集都不再是超键）。
- **找全所有候选键的方法**：
  1. **从未出现在任何 FD 右侧（RHS）的属性**，必然属于每一个候选键；
  2. 从一个超键出发，逐个尝试删除属性，只要 $X^+ = R$ 仍成立就删，得到一个候选键；
  3. 再检查能否通过**替换左侧（LHS）属性**（若某属性同时出现在左侧和右侧）找到其他候选键。

---

### 2. 范式与模式分解（Normal forms and decomposition）

#### 核心定义（Definitions）
- **数据冗余**会导致插入异常（insertion）、删除异常（deletion）和修改异常（modification）。一个关系的范式等级是它所满足的**最高范式**：$\text{1NF} \subset \text{2NF} \subset \text{3NF} \subset \text{BCNF}$。
- **1NF**：所有属性值为原子值（不可再分）。**主属性（Prime）**：属于**至少一个**候选键的属性；**非主属性（Non-prime）**：不属于任何候选键的属性。
- **2NF**：不存在任何**非主属性**对**任意候选键**的部分函数依赖（必须检查**所有**候选键）。
  - *考试高频考点*：若候选键均为**单属性**，则它没有非空真子集，不可能出现部分依赖 $\implies$ 满足 1NF 就自动满足 2NF！
- **3NF**：对每一个**非平凡**函数依赖 $X \to A$，满足 **$X$ 是超键** 或 **$A$ 是主属性**（消除非主属性对键的传递依赖）。
- **BCNF**：对每一个**非平凡**函数依赖 $X \to A$，**$X$ 必须是超键**。BCNF 更严格；任何违反 BCNF 的依赖，其决定因素都不是超键。

#### 极小覆盖 / 正则覆盖（Minimal cover / Canonical cover）
- **三个条件**：① 右侧均为单属性（single-attribute RHS）；② 左侧无冗余属性（left-reduced LHS）；③ 无冗余 FD。*注意：极小覆盖可能不唯一！*
- **三步求法**（严格按顺序，切勿颠倒 2、3 步）：
  1. **拆右部**：把多属性 RHS 拆成单属性（$X \to AB$ 拆成 $X \to A, X \to B$）；
  2. **去左部冗余属性**：对每条依赖 $X \to A$ 的每个左部属性 $B \in X$，测试去掉 $B$ 后在当前 $F$ 下 $(X - B)^+$ 是否仍包含 $A$（或等价地，验证属性闭包是否不变），若包含则删掉 $B$；
  3. **去冗余 FD**：对每条剩余依赖 $X \to A$，将其暂时从 $F$ 中移除得到 $F'$，在 $F'$ 下计算 $X^+$，若 $A \in X^+$ 则永久删除该 FD。

#### 3NF 合成算法、无损连接与 BCNF 分解（3NF synthesis, lossless join & BCNF）
- **3NF 合成算法（3NF synthesis）**：
  1. 先求极小覆盖 $F_m$；
  2. 对 $F_m$ 中每个**不同的左侧（LHS）**，合并其右部建一个关系模式 $R_i$；
  3. **候选键检查**：仅当所有已建关系都**不包含**原关系 $R$ 的任意一个候选键时，额外补充一个包含某候选键的关系；
  4. **去包含**：若某关系的属性集完全被另一个关系包含（subsumed），则删除前者。
  - **性质**：3NF 合成算法**必然无损连接**且**必然保持依赖**。
- **无损连接检验（Lossless-join test）**：
  - **二元检验**：$\{R_1, R_2\}$ 无损 $\iff R_1 \cap R_2$ 是 $R_1$ 或 $R_2$ 的超键（即 $(R_1 \cap R_2)^+ \supseteq R_1$ 或 $\supseteq R_2$）。
  - **多元检验**：可反复两两合并满足二元条件的子关系，或使用 **TEST_LJ（a/b 追逐法 / Chase 算法）**：当且仅当表格中**某一行全部变成 $a$** 时无损。
  - “无损（Lossless）”的含义 = 自然连接后**不产生虚假元组（no spurious tuples）**。
- **保持依赖（Dependency preservation）**：$(F_1 \cup \cdots \cup F_n)^+ = F^+$，其中 $F_i$ 是 $F$ 在 $R_i$ 上的投影。
- **BCNF 分解算法**：若某关系 $R_i$ 存在违反 BCNF 的非平凡依赖 $X \to Y$（$X$ 不是 $R_i$ 的超键），将 $R_i$ 替换为 **$(R_i - Y)$** 和 **$(X \cup Y)$**（或取 $Y = X^+ \cap R_i - X$），重复直到所有子关系都满足 BCNF。
- **3NF vs BCNF 权衡（Trade-off）**：
  - **3NF**：保证无损连接 + 保持依赖，但可能仍残留部分冗余；
  - **BCNF**：彻底消除基于 FD 的冗余且保证无损连接，但**可能丢失部分函数依赖**（导致更新时跨表校验代价高）。

---

### 3. 存储、缓冲区与索引（Storage, buffers and indexes）

#### 缓冲区管理（Buffer management）
- **缓冲池（Buffer pool）** = 内存中的一组**帧（frames）**，用于缓存磁盘页。每个帧维护 `pin count`（固定计数）、`dirty bit`（脏位）和 `timestamp`（时间戳）。
  - **命中（Hit）** = 无需磁盘 I/O；**缺失（Miss / Page fault）** = 从磁盘读入该页，若无空闲帧则按替换策略淘汰一个受害页（victim）。数据库代价由 **I/O 主导**。
- **三大替换策略（Policies）**：
  - **LRU（Least Recently Used）**：淘汰**最久未被访问**的页（注意：**命中 hit 也会刷新访问时间！**）。
  - **FIFO（First-In, First-Out）**：淘汰**最早进入缓冲池**的页（**命中不改变入队顺序**）。
  - **MRU（Most Recently Used）**：淘汰**最近刚刚被访问**的页（**命中也会刷新访问时间！**）。
  - 没有哪一种策略在所有场景下都是最优的。
- **顺序洪泛（Sequential flooding）**：当重复顺序扫描的页数**大于**缓冲池帧数（如 10 个帧反复扫 11 个页）时，**LRU 和 FIFO 几乎每次访问都会 Miss**；此时 **MRU**（或扫描提示 scan hint）表现最好。

#### 索引结构（Indexes）
- **数据项（Data entry $k^*$）的三种表示**（与索引技术正交，互不绑定）：
  1. 完整记录本身（whole record）；
  2. $\langle k, \text{rid} \rangle$（键值 + 单条记录 ID）；
  3. $\langle k, \text{rid-list} \rangle$（键值 + 同键值记录 ID 列表）。
- **聚簇 vs 非聚簇（Clustered vs Unclustered）**：
  - **聚簇索引**：数据文件按索引键顺序物理存放（每个文件**最多一个**聚簇索引）；
  - **非聚簇索引**：数据物理顺序与索引不一致。
- **稠密 vs 稀疏（Dense vs Sparse）**：
  - **稠密索引**：每个搜索键值至少有一个索引项；
  - **稀疏索引**：每个**数据块（page/block）**只有一个索引项，因此**必须建立在聚簇（有序）数据文件上**（非聚簇文件不能建稀疏索引！）。
- **树形索引 vs 哈希索引**：
  - **树形索引（ISAM、$\text{B}^+$-tree）**：同时支持**等值查询（equality）**和**范围查询（range searches）**；
  - **哈希索引（Hash indexes）**：仅支持**等值查询**，**不支持范围查询**。
- **$\text{B}^+$-树（$\text{B}^+$-tree）**：
  - 动态、高度平衡；所有叶子节点通过指针相连（方便范围扫描）；除根节点外每个节点填充率 $\ge 50\%$（阶为 $d$ 时，每个节点容纳 $d \sim 2d$ 个键）。
  - **分裂规则（必背）**：**叶节点分裂时复制上升（copy up）**（右半部分最小键保留在叶子同时复制一份到父节点）；**内部节点分裂时推上升（push up）**（中间键移入父节点，不留在原层）。
- **其他索引速览**：
  - **ISAM**：静态索引结构；新插入只能挂到溢出链（overflow chains），随时间推移性能退化。
  - **可扩展哈希（Extendible hashing）**：使用目录（directory），维护全局深度（global depth）与局部深度（local depth），仅分裂溢出的那个桶。
  - **线性哈希（Linear hashing）**：无目录，按轮询（round-robin）顺序依次分裂桶，允许少量溢出页。

---

## 第三部分：事务管理与故障恢复（补充 Revision Sheet，Weeks 12–13）

> **为什么必须补充这部分**：官方没有发布 Quiz 3 Revision Sheet，但 **2025–2026 期末卷 Question 5 独占 22 分**，Assignment 2 Q2 也重点考了本部分。以下完全依据 `Trans1.pptx`、`Tans2.pptx` 与 Tutorial 6 提炼。

### 1. 事务与 ACID 特性
- **Atomicity（原子性）**：事务要么全部执行，要么全部不执行（由**恢复管理器 / Undo** 保证）。
- **Consistency（一致性）**：事务正确执行后，数据库从一个一致状态转移到另一个一致状态。
- **Isolation（隔离性）**：事务在提交前，其修改不对其他事务可见（由**并发控制 / 锁** 保证；破坏隔离性会导致 Lost Update、Incorrect Summary、Temporary Update/Dirty Read 问题）。
- **Durability（持久性）**：事务一旦提交，其修改永久生效，即使后续系统崩溃也不丢失（由**日志 / Redo** 保证）。

### 2. 调度分类与可恢复性层次（Schedules）
包含关系：**Strict (SS) $\subset$ Avoid Cascading Aborts (ACA) $\subset$ Recoverable (RS)**（反之不成立）：
- **可恢复调度（Recoverable, RS）**：如果 $T_2$ 读了 $T_1$ 写的值，则 $T_1$ 必须在 $T_2$ 之前提交。
- **无级联回滚（Cascadeless / ACA）**：事务只能读取**已提交**事务写入的值（无脏读）。
- **严格调度（Strict, SS）**：事务 $T_1$ 写入的数据项，在 $T_1$ 提交或中止前，其他事务既不能读、也不能覆盖写。

### 3. 冲突可串行化与前驱图（Conflict Serializability & Precedence Graph）
- **冲突操作（Conflicting operations）**：满足以下三点的一对操作 $O_1, O_2$：
  1. 属于**不同事务**（$T_i \neq T_j$）；
  2. 操作**同一个数据项** $X$；
  3. **至少一个是写操作**（即 `R-W`、`W-R`、`W-W`；注意 `R-R` 不冲突！）。
- **前驱图（Precedence / Schedule Graph）构造方法**：
  - 每个事务画一个顶点；
  - 若调度中存在冲突操作 $O_1 \in T_i$ 在 $O_2 \in T_j$ **之前**执行，则画一条有向边 **$T_i \to T_j$**。
- **判定定理**：调度 $S$ 是**冲突可串行化**的 $\iff$ 前驱图**无环（acyclic）**。
  - 若无环：对前驱图做**拓扑排序**即得等价串行调度；
  - 若有环：不是冲突可串行化，写出具体环（如 $T_1 \to T_2 \to T_3 \to T_1$）。
- **视图等价（View equivalent）**（概念防偏题）：① 相同的初始读；② 相同的读-写来源关系；③ 相同的最终写。冲突可串行化 $\implies$ 视图可串行化（反之不成立，仅当存在盲写 blind write 时可能有差异）。

### 4. 两阶段锁协议（2PL）与死锁（Deadlock）
- **锁兼容矩阵**：`S(读锁)` 与 `S` 兼容；`X(写锁)` 与 `S`、`X` 均冲突。
- **Basic 2PL（基本两阶段锁）**：
  - **增长阶段（Growing Phase）**：只能申请锁，不能释放任何锁；
  - **缩减阶段（Shrinking Phase）**：只能释放锁，一旦释放第一个锁就**不能再申请任何新锁**。
  - **性质**：保证**冲突可串行化**，但**不能避免级联回滚**，也**不能避免死锁**。
- **Strict 2PL（严格 2PL）**：在 2PL 基础上，所有**排他锁（X 锁）**必须持有到事务提交/中止才释放（避免级联回滚）。
- **Rigorous 2PL（强严格 2PL，见 Assignment 2 Q2）**：所有锁（包括 S 锁和 X 锁）都持有到事务提交/中止时一并释放（增长阶段一直持续到提交前最后一个锁请求完毕）。
- **死锁检测（Deadlock Detection）**：画**等待图（Wait-for Graph）**——若 $T_i$ 正在等待 $T_j$ 持有的锁，画边 $T_i \to T_j$；**图中有环 $\iff$ 发生死锁**。
- **死锁预防（Deadlock Prevention）**（按时间戳决定优先级，**时间戳越小 = 越老 = 优先级越高**；假设 $T_i$ 请求 $T_j$ 持有的锁）：
  - **Wait-Die（非抢占）**：老等小，小自杀（若 $T_i$ 更老则 $T_i$ 等待，否则 $T_i$ 中止/回滚）。
  - **Wound-Wait（抢占）**：老伤小，小等老（若 $T_i$ 更老则强迫 $T_j$ 中止，否则 $T_i$ 等待）。
  - *关键细节*：被中止的事务重启时**必须保留原来的时间戳**（防止饥饿）。

### 5. 基于日志的故障恢复（WAL & Checkpoints）
- **先写日志原则（Write-Ahead Logging, WAL）**：
  1. 数据修改落盘前，**旧值（old value）**必须先强制写入磁盘日志（保障 Undo）；
  2. 事务被视为提交前，**新值（new value）与 commit 记录**必须强制写入磁盘日志（保障 Redo）。
- **检查点（Checkpoint）作用**：将缓冲池中所有已修改的脏页强制刷盘并写 checkpoint 标记，缩短崩溃恢复时的重做范围。
- **崩溃重启判定口诀（必考 8 分！）**：
  | 事务状态（相对于 Checkpoint 和 Crash 时刻） | 恢复动作 | 理由 |
  |---|---|---|
  | **在 Checkpoint 之前已经 `commit`** | **Nothing to do（无需操作）** | Checkpoint 时其修改已强制刷入磁盘。 |
  | **在 Checkpoint 之后、Crash 之前 `commit`** | **REDO（重做，用 `new_value`）** | 事务已提交但修改可能仍在内存缓冲池未落盘，须保证持久性。 |
  | **在 Crash 时仍未 `commit`**（无论是否在 Checkpoint 前开始） | **UNDO（回滚，用 `old_value`）** | 事务未提交但部分脏页可能已被换出落盘，须保证原子性。 |

*(注：如需还原具体数据项最终值，UNDO 通常从日志尾部往前按逆序恢复 `old_value`，REDO 从 checkpoint 往后按顺序重放 `new_value`。)*
