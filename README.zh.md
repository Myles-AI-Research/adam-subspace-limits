# 使用 Adam 时，换基何时能保护原有输出？

[English](README.md)

设想要让一个标注器支持一门新语言。训练之前，你可以同时改动两个相邻矩阵，并让它们的乘积完全不变。标注器起初给出的预测与原来一模一样。换到新坐标下学习，能保住它已经学到的东西吗？

对于**表征冻结、读出层为线性层**的情形，能否对所有可能的梯度历史都做到这一点，可以根据子空间夹角算出。在理想的符号更新极限下，如果某个方向所对应的主夹角的正弦平方恰为二分之一，就需要三个坐标。只要略高于这个阈值，两个坐标就够了。当 Adam 的稳定项为正时，判据会改变。另一项结果给出了在满足首步增益要求时，最坏相对干扰能降到的最低值。

[论文](paper.pdf) · [LaTeX 源文件](paper.tex) · [构建说明](BUILD.md) · [Lean 证明](Certificate.lean) · [实验方案](Protocol.md) · [前人工作与研究范围](Prior.md)

重参数化可以改变学习过程，[SIB](https://openreview.net/attachment?id=p6MoyF2fiq&name=pdf) 已经利用这一点来保留旧知识。我们要问的是**一个固定映射是否存在，以及它能做到什么程度**。论文推导出精确的维数预算，将其推广到长梯度历史，并给出增益约束下的权衡关系。这是 1.1.1 版研究札记，未经外部同行评审。

实验另行采用了一种启发式白化方法。在从英语迁移到德语的标注任务上，探索性地扩大各层学习率的搜索网格后，全网络训练的劣势从 7.32 个百分点缩小到 0.12 个百分点。按原规则，只用一次梯度的预测器在九个有害情形中仅识别出三个。只训练输出头所获得的增益，对全模型迁移的参考价值有限。

## 八次试验能替代 105 次吗？

[v1.1.0](https://github.com/Myles-AI-Research/adam-subspace-limits/releases/tag/v1.1.0) 新增的研究测试了两份用于全网络微调的候选短名单，微调采用 Adam 和 PCA 缩放。在三个新的迁移任务上开始训练前，两份名单就已经固定。最终设置仍由每个新任务的验证集选出。表中数值是每个迁移任务在五个分别进行预训练的数据块上的新任务测试准确率均值。

| 迁移任务 | 固定的八个候选 | 从以往验证结果学到的八个候选 | 全部 105 个候选 |
|---|---:|---:|---:|
| 意大利语到葡萄牙语的标注迁移 | 59.32% | 58.69% | 59.10% |
| 荷兰语到波兰语的标注迁移 | 42.99% | 42.99% | 42.99% |
| MNIST 到 USPS 的数字识别迁移 | 39.36% | 42.08% | 42.08% |

在数字识别任务上，固定的八个候选未能达到[误差不超过一个百分点的要求](MenuProtocol.md)。学到的八个候选覆盖了 15 个全网格验证最优设置中的 14 个。三种搜索方式各有两个测试块超出旧任务的限制，共有 15 个测试块。若旧任务交叉熵增加超过 0.075 nat，或旧预测中有超过 10% 发生变化，就判该块失败。

**给每种方法各自分配八次试验，比较结果就会改变。** 在 USPS 上，投影法采用固定的八个候选时得分为 34.38%，改用自己的八个候选后得分为 45.42%，且后一种设置下旧任务没有一次失败。两份 PCA 短名单在该任务上各有一次失败。将候选数从 105 个减至八个，计入的更新次数从 3,150 次降至 240 次。我们只缩小了共同搜索的范围，没有测量实际用时是否相应减少。这些结果来自小模型。

[第 11–12 节](paper.pdf)报告了失败情况与回放对照。第 13 节和 [Lean 证明](Muon.lean)核验了全矩阵 Muon 的一种[已知对称性](Prior.md)。只要梯度、动量和标量调度彼此对应，在精确算术下，施加固定正交旋转再撤销旋转后，得到的轨迹保持不变。降低精度或状态不匹配都可能破坏这种一致性。

## 先做离线核验

请使用 Python 3.11 或更高版本以及 NumPy（测试版本为 2.3.2）。在新解压的目录中运行，保持断言开启。这项检查无需网络、模型、编译器或语言数据。

```sh
python -B verify.py
python -B tables.py
```

第一条命令核对 SHA-256 清单，运行数值测试，并根据两项研究的结果重建汇总数据。检查范围还包括表 3 和表 4 对应的[八次试验候选清单](menus.json)、[新评分](menu_scores.json.gz)、[独立的选择核验](menu_report.py)和[额外回放对照](half.py)。第二条命令将 LaTeX 表格的全部 28 行与存档的 [Typst 源文件](paper.typ)逐行比对。它根据 [scores.json.gz](scores.json.gz) 和 [wide.json.gz](wide.json.gz) 独立重算表 1、表 2 以及预测计数，再根据后续实验的测量结果核对表 3 和表 4。[report.py](report.py) 和 [expanded.py](expanded.py) 打印各实验组的旧任务保留情况、失败记录和运行时间。[sensitivity.py](sensitivity.py) 给出可行方案的数量和额外的比较结果。实际用时以及按实际用时设定截止条件时的选择可能有所不同。

如只需运行数学示例，请执行 `python -B geometry.py`、`python -B cumulative.py` 和 `python -B check.py`。[geometry.py](geometry.py) 接受列向量标准正交的矩阵。它的 `width` 参数是用精确有理数表示的正弦值的**平方**。数值旋转辅助程序会主动拒绝边界不明确的情形。[cumulative.py](cumulative.py) 支持精确的有理数比较，包括中间开平方结果为有理数时的角度容差比较。这些小工具无法为浮点训练提供保证。尤其是在理论值应为零的位置取符号，可能会把舍入误差放大为一个完整步长的更新。测试脚本会给出这样的例子。

## Lean 4

通过 elan 安装 [lean-toolchain](lean-toolchain) 指定的工具链。依赖版本由 [lake-manifest.json](lake-manifest.json) 锁定。首次构建需要获取外部 mathlib 相关包，并占用较多磁盘空间。请在仓库根目录运行以下命令。若依赖已构建，可跳过第一条。

```sh
lake exe cache get
lake build
lake env leanchecker -v Certificate
lake env leanchecker -v Gain
lake env leanchecker -v Radii
lake env leanchecker -v Limits
lake env leanchecker -v Muon
```

本地运行使用 Lean 4.36.0、修订版本为 fc4f59e577feb1a4956671bc04ac18aaaf8cd842 的 mathlib 和缓存的依赖。最初的四个目标已在 1.0 版中构建，第五个目标新增了 Muon 核验。项目的每个模块都基于其导入项进行了重放，未从基本原理重新核验 mathlib。导入时，编译器会建议使用较新的模块布局。导出的核验结果只依赖 propext、Classical.choice 和 Quot.sound，或其中一部分。项目未引入自定义公理，也没有证明占位符。

| 论文 | Teach 命名空间中已核验的声明（原有结果） | 范围 |
|---|---|---|
| 引理 1 和定理 2 | [Certificate.lean](Certificate.lean)、crossings、block_test、budget、build、ungrouped、raw_lower、principal_criterion | 有限实向量族、任意行与零行、带符号的比例类、严格宽度条件、压缩、显式见证和所有加权历史。Lean 判据的输入 s 是由各正弦值的**平方**组成的向量。旧向量 P 是主向量族的投影。 |
| 引理 1 和推论 3 | [Radii.lean](Radii.lean)、radii、small | 用直接消元法证明有限个不同尺度下的消去性质，以及小梯度情形的推论。有限情形的定理使用半径除以稳定项所得的值。 |
| 定理 4 | [Limits.lean](Limits.lean)、dwell、triangular、auxiliary_injective | 入口状态可变但有界时的常值段极限、在包络趋于零时对 Cesàro 平均的控制，以及小残差投影的补投影的单射性。 |
| 定理 5 和示例 | [Gain.lean](Gain.lean)、variance、turn、plane、gain、frontier、twoLayer、coupled、carry、indistinguishable | 谱上的标量优化、可达的平面界、首步增益不等式及反例的代数推导。 |

以下内容仍仅有论文中的证明，包括一般的主向量分解、向未用旧维度作正交扩张、稳定项为正时带符号比例类的一般构造、角度变换、凸包论证，以及完整矩阵优化器的实现。Lean 结果给出的是主坐标下的判据。它不对数据、神经网络、从源代码到二进制文件的转换或数值精度作出保证。

## 重新构建论文

1.1.1 版将同一项研究重新排版为 JMLR 样式的独立预印本。研究结果、测量数据、五个 Lean 模块和证明范围均未改变。[LaTeX 源文件](paper.tex)用于构建[当前 PDF](paper.pdf)。[早期源文件](paper.typ)作为表格核验的输入予以保留。与之对应的 [v1.1.0 PDF](https://github.com/Myles-AI-Research/adam-subspace-limits/blob/v1.1.0/paper.pdf) 仍可获取。

请使用 Python 3.11 或更高版本、已加入 PATH 的 Tectonic 0.17.0 和[指定版本的官方样式文件](BUILD.md)。在隔离环境中进入本目录，运行以下命令。

~~~sh
python -m pip install -r requirements.txt
python -B get_style.py
python -B build.py
python -B check_pdf.py
~~~

样式文件从上游仓库下载，使用前会先核验。首次构建可能需要获取 TeX 资源。如需另行离线构建，请先运行 `python -B build.py --cached --output rebuilt.pdf`，再运行 `python -B check_pdf.py rebuilt.pdf`。校验和对应的是发布时的文件字节。具体输入和诊断信息见 [BUILD.md](BUILD.md)。

## 重跑研究实验

在隔离环境中安装 PyTorch、NumPy 和 scikit-learn。CPU 实验使用 torch 2.8.0+cpu、numpy 2.3.2 和 scikit-learn 1.7.2。语言实验使用 torch 2.6.0+cu118、numpy 2.3.3 和一块 RTX 4060 Laptop 显卡。请将 BLAS 线程数设为一。语言实验也支持 CPU，但运行可能较慢，选出的设置也可能不同。请明确指定设备，计时时避免同时运行其他负载。

```sh
python -B bench.py shift --out digits
python -B bench.py turn --out digits
python -B verify.py digits
python -B stress.py shift cpu . more
python -B stress.py turn cpu . more
python -B verify.py more --wide
```

如需用单个随机种子快速运行，请在一条 bench 命令中加入 `--seed 41`。如要运行语言实验，请将未经修改的 [English EWT](https://raw.githubusercontent.com/UniversalDependencies/UD_English-EWT/r2.16/en_ewt-ud-train.conllu) 和 [German GSD](https://raw.githubusercontent.com/UniversalDependencies/UD_German-GSD/r2.16/de_gsd-ud-train.conllu) 的 r2.16 训练文件分别命名为 `en_ewt.conllu` 和 `de_gsd.conllu`，放入单独的数据目录。程序会核对两个文件的 SHA-256 值。

```sh
python -B bench.py pos --device cuda --folder data --out language
python -B verify.py language
python -B stress.py pos cuda data more_language
python -B verify.py more_language --wide
```

每次运行请使用各自独立的空结果目录。核验程序会将提供的所有实验单元与存档的验证集测量值及不依赖时间的选择结果逐一比较。选中的学习率必须严格一致，评分容差为 0.00005。更换设备或库可能影响得分接近时的选择。完整的主实验涵盖 78 个实验单元、8,151 次非零学习率试验。探索性扩展涵盖 26 个实验单元、6,968 次试验，其中包含重叠项。第二份候选清单为 A 和 B 分别添加独立的学习率，最低为 0.00005，最高为 0.08。在这个笛卡尔积中，上游学习率的上限为 0.0125。它先重复主清单中的试验。两组实验存在重叠，并使用相同的评估集划分。

每条记录标明任务、随机种子、训练范围和 dropout 设置。学习率元组按 B、A、上游的顺序排列，按可训练的参数组截取。验证或测试向量含五个数，依次是新任务准确率、新任务交叉熵（CE）、旧任务准确率、旧任务交叉熵，以及与旧预测不一致的比例。准确率和不一致率用小数比例表示。CE 使用自然对数。测试结果映射只存储未改动的模型和选中的候选。计时包括探测、准备、训练和验证。回放使用等量的新任务监督数据，并在每一步额外加入同样大小的一批旧数据。该比较用于经验诊断。简单投影组和 SIB 组将各自的原理应用于相邻矩阵，未完整复现其他系统。

## 新迁移任务下的八次试验预算

[预先确定的方案](MenuProtocol.md)将开发与评估分开。[menus.py](menus.py) 只用以往的验证结果，为每种方法学习各自的八个候选。[menus.json](menus.json) 固定了候选清单和网格索引。I 保持坐标不变，S 采用带截断的 PCA 缩放，P 在主成分基下冻结方差最大的四分之一读出矩阵列，R 额外加入一整批旧数据，H 将原来的批量大小在新旧数据之间平分。所有层都更新。每份报告的清单均可额外使用一个未经改动的检查点，该检查点不计入预算。每组八次试验需要 240 步微调。R 使用的样本数是原来的两倍。试验次数相同并不意味着运行时间或离线搜索开销相同。

运行 `python -B menu_report.py` 可查看配对差值、各次失败、更严格的选择规则和所有对照清单。[menu_scores.json.gz](menu_scores.json.gz) 只含汇总指标和核验元数据。[menu_controls.py](menu_controls.py) 单独重建开发阶段的选择，将验证得分与各方法共用的 4,096 组随机八次试验方案的得分比较，并检查省略一个开发数据来源的影响。这项附加诊断不改变已经锁定的决定。

若要重新训练，请只在各数据源允许的范围内使用本地数据。训练文件需由读者自行获取。显式调用 [fetch_menu.py](fetch_menu.py) 可下载这些文件，也可以按照脚本哈希表中的文件名，将未经修改的文件放入数据目录。标注任务使用 Python 3.12、PyTorch 2.6.0+cu118 和 NumPy 2.3.3。数字识别任务使用 Python 3.13、PyTorch 2.8.0+cpu 和 NumPy 2.3.2。下列两个 Python 可执行文件名分别代表上述环境，请用本地路径替换。若只做离线核验，只需按开头的离线核验一节操作。

```sh
python -B fetch_menu.py data
python -B menus.py
python-pos -B menu_run.py val it-pt data scores --device cuda
python-pos -B menu_run.py val nl-pl data scores --device cuda
python-digits -B menu_run.py val mn-us data scores
python -B menu_report.py validation scores
python-pos -B menu_run.py test it-pt data scores --device cuda
python-pos -B menu_run.py test nl-pl data scores --device cuda
python-digits -B menu_run.py test mn-us data scores
python -B menu_report.py scores
```

开始时请使用空的 scores 目录。在重跑测试之前，这些命令共拟合 6,420 个非零候选设置。若只运行一个实验单元，可以在某项任务的两个阶段都加上 `--seed 103`。生成最终完整报告需要全部实验单元。测试命令在同一设备上重建检查点，并核对权重、数据划分、小批次和验证结果。独立报告会核对选择结果。如要根据新评分生成存档，请用各文件去掉扩展名后的文件名作键，合并 JSON 对象，再用 gzip 压缩所得 JSON，勿对内层键排序。验证用哈希值取决于这些键的插入顺序。要使用另一套实现核验胜出的设置，请在解压目录中运行以下命令。

```sh
python-pos -B menu_replay.py data it-pt --device cuda --extra
python-pos -B menu_replay.py data nl-pl --device cuda --extra
python-digits -B menu_replay.py data mn-us --extra
```

这套重放程序默认采用存档的选择结果。要核验新一轮运行，请传入 `--scores scores`。它沿用同一模型和框架，重新解析原始文件，按名称对参数重新分组，重算坐标变换，重新拟合选中的模型，并用双精度对数概率评分。可选的额外核验还包括各方法自有清单中落选的候选，以及S 在验证集上的参数搜索范围。使用随附评分时，还会复核下文事后增补的 H 试验。指纹必须完全一致。驱动程序或后端的变化可能改变原始检查点。只有输入与权重匹配后，评分才采用 0.00005 的容差。

### 额外的回放检查

原来的 H 对照组（报告中标为 H own）借用了 R 的学习率。事后补做的压力测试为 H 提供了一套自己的候选组合（贪心目标相同，新增 1,365 次开发试验），以及八个共用的标量学习率。这样可以检查，用两倍样本学到的清单是否让使用等量样本的对照组处于劣势。两份清单有两个设置相同，因此补充测试任务在每个实验块中使用 14 种不同的试验设置。预先约定的比较保持不变。离线命令 `python -B half.py` 会核对选择结果，并从 [half.json.gz](half.json.gz) 读取和打印附加结果。

要重新拟合 H，还需获取上文所述的英语和德语文件，并为最初的两种数字图像变换安装 scikit-learn。使用一个新目录保存输出，按顺序运行以下命令。标注任务使用 GPU 环境，图像任务使用 CPU 环境。脚本会使用研究中为各项任务指定的设备。

```sh
python-pos -B half.py dev pos data hlogs
python-digits -B half.py dev shift data hlogs
python-digits -B half.py dev turn data hlogs
python -B half.py lists hlogs
python-pos -B half.py val it-pt data hlogs
python-pos -B half.py val nl-pl data hlogs
python-digits -B half.py val mn-us data hlogs
python-pos -B half.py test it-pt data hlogs
python-pos -B half.py test nl-pl data hlogs
python-digits -B half.py test mn-us data hlogs
```

请只在单独的工作副本中运行 `python -B half.py pack hlogs`。它会在脚本所在目录写入新的 half.json.gz。原始清单对应的是分发时的文件字节。附加对照会将其旧基线和共用评分与存档比对。若要与这些确切的测量结果比较，请使用列出的环境。这项核验和随机清单诊断都不构成新的独立测试。

## 旋转对照

[Muon.lean](Muon.lean) 针对实数算术下的有限多项式实现证明了一种已知对称性。`MuonCheck.ns_rot` 和 `dir_rot` 涵盖矩形矩阵及转置分支。`update_rot`、`history_rot` 和 `identical_back` 涵盖随坐标变换的动量、可选的 Nesterov 混合、相匹配的标量调度，以及任意有限长度的对应梯度序列。当相邻两个线性层都使用该规则，且乘积的导数由乘积的函数给出时，`both_rot` 和 `same_product` 核验两层的耦合更新。在使用实践中常用的正稳定项时，这也涵盖秩亏和零梯度的情形。这里没有核验浮点代码。使用 CPU 版 PyTorch 运行 `python -B muon_check.py`，可查看用于区分算术精度、分块、过时状态和混用 Adam 读出层等因素影响的示例。

## 署名与再利用

再利用时，请引用 *When can a change of basis protect old outputs under Adam?* 的 [v1.1.1 版](https://github.com/Myles-AI-Research/adam-subspace-limits/tree/v1.1.1)，附上适用的许可证链接并说明改动。请保留各项声明和前人工作的链接。本项目使用 OpenAI Codex 协助研究、编程、证明、实验和写作。

* 原创研究代码、Lean 源文件、构建配置和代码片段采用 [MIT 许可证](LICENSE)。预印本辅助工具 `build.py`、`check_pdf.py` 和起草文稿时使用的空白模板保留其[单独的 MIT 声明](STYLE-LICENSE)。请保留适用的版权声明和许可声明。JMLR 官方样式文件是外部依赖，适用上游自己的声明。依赖清单属于引用外部项目的构建元数据。
* 原创论文正文、源文件、表格、Markdown 以及汇总测量数据中可能存在的原创汇编权利均采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。我们不对单纯的事实与哈希值附加限制。
* 第三方数据和软件包仍适用各自条款。本项目不含语料文本、图像样本、特征、模型权重或第三方源码树。参见 Universal Dependencies 的 [English EWT](https://universaldependencies.org/treebanks/en_ewt/) 和 [German GSD](https://universaldependencies.org/treebanks/de_gsd/)（CC BY-SA 4.0，署名归各树库贡献者）。scikit-learn 的数字数据来自 E. Alpaydin 和 C. Kaynak 的 [Optical Recognition of Handwritten Digits](https://doi.org/10.24432/C50P49)，UCI，CC BY 4.0。图像的平移和旋转在本地进行。v1.1.0 PDF 中嵌入的 Libertinus 字体子集适用 [SIL 开放字体许可证](https://github.com/alerque/libertinus/blob/master/OFL.txt)。项目许可证不涵盖外部作品与超链接。

在上述早期 PDF 中，New Computer Modern Math Book 字体子集保留 [GUST 字体许可证](https://tug.org/fonts/licenses/GUST-FONT-LICENSE.txt)，版权归 Antonis Tsolomitis 所有（2019-2026 年）。v1.1.1 PDF 嵌入了采用 GUST 字体许可证的 [Latin Modern](https://ctan.org/pkg/lm) 字体子集，以及采用 SIL 开放字体许可证的 [AMSFonts](https://ctan.org/pkg/amsfonts) 字体子集，其中包括 Computer Modern 和 MSBM（版权归美国数学学会所有，1997、2009 年）。字体文件不单独提供。

后续研究使用以下树库的 r2.16 训练文件，并向相应的树库贡献者致谢。[Italian ISDT](https://github.com/UniversalDependencies/UD_Italian-ISDT/tree/r2.16) 采用 CC BY-NC-SA 3.0，[Portuguese Bosque](https://github.com/UniversalDependencies/UD_Portuguese-Bosque/tree/r2.16) 和 [Dutch Alpino](https://github.com/UniversalDependencies/UD_Dutch-Alpino/tree/r2.16) 均采用 CC BY-SA 4.0，[Polish LFG](https://github.com/UniversalDependencies/UD_Polish-LFG/tree/r2.16) 采用 GPL 3.0。数字数据来源为 LeCun、Cortes 和 Burges 的 [MNIST](https://docs.pytorch.org/vision/stable/generated/torchvision.datasets.MNIST.html)，以及 [LIBSVM 托管的 USPS 训练数据](https://www.csie.ntu.edu.tw/~cjlin/libsvmtools/datasets/multiclass.html#usps)。我们不对这些数据集或外部托管的材料授予任何权利。下载前请查阅适用条款。本项目不含训练记录、逐样本的模型输出或模型产物。
