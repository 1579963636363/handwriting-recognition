# 数据集目录说明

本目录存放手写识别系统数据集的**类别表、验证集划分元数据、真实样本与校验和**，以及完整数据集的获取/重建方式。完整预处理数据集体积约 2.59 GiB（29 个 `.npy`/`.json` 文件），超过 GitHub 单文件 100 MB 限制，且汉字部分派生自 CASIA-HWDB（按中科院自动化所条款仅限课程内部使用，不宜公开再分发），因此完整数据不直接提交到 Git 仓库，而是通过本节说明的方式获取。

## 1. 目录结构

```
数据集/
├── chinese/            classes.json、val_meta.json（类别表与验证集划分）
├── chinese_aug/        classes.json
├── chinese_real/       classes.json
├── latin/              classes.json、val_meta.json
├── latin_cap8000/      classes.json
├── 样本/
│   ├── <子集>_样本500_图像.npy   每个子集 500 张真实训练图（uint8，N×48×48，白字黑底）
│   ├── <子集>_样本500_标签.npy  对应标签（int16）
│   └── <子集>_示例120张.png      120 张可视化预览（含样本序号与标签）
├── 校验和_SHA256.txt   完整 dataset/ 目录下全部 29 个文件的 SHA-256
└── README.md
```

## 2. 数据集来源、规模与用途

| 子集 | 来源 | 用途 | 训练 / 测试 / 验证 | 类别数 |
| --- | --- | --- | --- | ---: |
| `latin` | MNIST（HuggingFace `ylecun/mnist`）+ EMNIST ByClass（`Royc30ne/emnist-byclass`） | 拉丁字母数字主训练集 | 412,897 / 68,405 / 12,388 | 62 |
| `latin_cap8000` | 由 `latin` 每类封顶 8,000 重采样 | 拉丁双模型融合的对比模型训练集 | 319,238 / 68,405 / 无独立验证集 | 62 |
| `chinese` | CASIA-HWDB 1.0（HuggingFace `UndefinedCpp/casia-char-1`，train chunk 2–31） | 汉字主训练集 | 211,347 / 14,984 / 7,510 | 3,755 |
| `chinese_real` | 由 `chinese` 训练图按真实笔宽重新渲染 | 粗笔画汉字模型微调 | 45,060 / 无 / 无 | 3,755 |
| `chinese_aug` | `chinese_real` + 几何增强 | 粗笔画汉字模型微调 | 45,060 / 无 / 无 | 3,755 |

每个子集的 `classes.json` 含 `classes`（类别顺序，模型输出索引即为此顺序）、`train_counts` 与 `img_size`；`val_meta.json` 记录验证集切分比例、随机种子与样本数。所有图像统一为 **48×48 灰度、白字黑底、数值 0~255（uint8）**，推理前由 `common.prepare_image` 反色并归一化到 0~1。

## 3. 本目录已包含的内容

- 各子集类别表 `classes.json` 与验证集元数据 `val_meta.json`（与完整数据一致，可直接核对模型输出类别）；
- 每个子集 500 张真实训练样本（`.npy`，可用 `numpy.load` 直接查看）及可视化 PNG 预览；
- 完整 `dataset/` 下 29 个文件的 SHA-256 校验和（`校验和_SHA256.txt`），下载或重建后逐项比对即可确认一致。

## 4. 完整数据集获取方式

### 4.1 GitHub Releases 分卷包（维护者上传后可用）

完整预处理数据按 7z/zip 分卷打包后发布在本仓库 Releases 页：

- 标签：`dataset-v1`
- 地址：https://github.com/1579963636363/handwriting-recognition/releases/tag/dataset-v1
- 下载全部分卷并解压到 `手写识别训练集/dataset/`，使目录结构满足 `dataset/latin/`、`dataset/chinese/` 等。

### 4.2 从公开原始数据本地重建（推荐，不依赖 Release）

仓库根目录的《方案_原始数据下载与重建.md》给出了 37 个公开原始文件（约 0.79 GB）的精确清单、下载地址、落地文件名和重建命令。按以下顺序在 `手写识别训练集/` 下执行，即可得到与 `校验和_SHA256.txt` 一致的五个子集：

```bat
python prepare_data.py --raw D:\hwr_raw --max-upper 30000 --max-lower 30000
ren dataset\latin latin_full
python prepare_data.py --raw D:\hwr_raw
ren dataset\latin latin_cap8000
ren dataset\latin_full latin
python make_realistic_chinese.py          :: 生成 chinese_real 与 chinese_aug
```

### 4.3 课程内部压缩包

课程内部使用的打包文件为 `数据集_手写识别_20261213.7z`（解压约 2.59 GiB，29 个文件），由任课教师/课程组渠道分发，解压后即为 `dataset/` 目录。

## 5. 使用注意

1. 图像是**白字黑底**，不是常见的黑字白底；`common.prepare_image` 会负责反色。
2. `latin` 与 `chinese` 中的 `val_*.npy` 是从训练集分层切出的独立验证集，训练时需用 `val_index.npy` 从训练集中排除，不能混回训练集，否则验证分会虚高。
3. `chinese_real`、`chinese_aug` 没有测试集，只用于粗笔画模型微调；评估仍使用 `chinese/test_*.npy`。
4. `chinese` 的 3,755 类中混有 171 个由 CASIA 原始数据带入的 ASCII/符号类，属已知现象。
5. 完整数据下载或重建后，请用 `校验和_SHA256.txt` 核对文件哈希；如不一致，说明文件损坏或重建参数有误。
