# 模型目录说明（训练好的参数与运行环境配置）

本目录存放手写识别系统实际部署的 4 个 PyTorch 检查点，均由 `torch.save` 的检查点字典保存（含 `state_dict`、`classes`、模型宽度等字段）。

## 1. 训练好的参数文件

| 文件 | 任务 | 宽度 w | 类别数 C | 可训练参数 | 大小（字节） | 推理用途 |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| `latin_cnn.pt` | 拉丁 | 32 | 62 | 598,942 | 2,419,018 | 拉丁（数字+大小写字母）主模型，双模型概率融合权重 0.5 |
| `latin_cnn_cap8000.pt` | 拉丁 | 32 | 62 | 598,942 | 2,418,954 | 拉丁对比模型（每类封顶 8000 训练），融合权重 0.5 |
| `chinese_cnn.pt` | 汉字 | 40 | 3755 | 2,115,555 | 8,534,858 | 汉字细笔画（扫描件）主模型 |
| `chinese_cnn_stroke2.pt` | 汉字 | 40 | 3755 | 2,115,555 | 8,535,050 | 汉字粗笔画路由模型（墨迹占比 > 0.09 时启用） |

## 2. SHA-256 校验和

```
9d26a8ffb9e14a87ea3e1e8225aacccf1d07db53b6ce3a308d6b71c69692bbf9  latin_cnn.pt
a173f831e264383c19e42f0c8a76117a3f9031ab1647d99e9ed2571009422bf5  latin_cnn_cap8000.pt
9325faab42d4332748f99f0c52709e015ec1e4f418f2ba0fb5df4bd9b3f9fb31  chinese_cnn.pt
ed70961fd9b831a464bbec7fce162d72030373725300cda9dd3ef2e7b1153d7d  chinese_cnn_stroke2.pt
```

## 3. 运行环境配置说明

| 项目 | 配置 |
| --- | --- |
| 操作系统 | Windows 11（10.0.26300） |
| CPU / GPU | Intel Core i7-14650HX；NVIDIA GeForce RTX 4060 Laptop GPU（推理在 CPU 上即可运行） |
| 编程语言 | Python 3.10 及以上（开发与评测环境为 Python 3.13.14） |
| 深度学习框架 | PyTorch 2.x（开发环境 2.11.0 + CUDA；CPU 版亦可推理） |
| 其他依赖 | NumPy≥1.24、Pillow≥10.0、pywebview≥5.0（桌面界面）、pandas/pyarrow（仅重建数据集时需要）、opencv-python（仅粗细微调脚本需要） |

安装依赖：

```bat
python -m pip install -r requirements.txt
:: 国内网络可加速
python -m pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

检查点加载示例（推理时需使用与训练相同的 48×48 预处理链，见 `手写识别训练集/common.py` 的 `prepare_image`）：

```python
import torch
ckpt = torch.load("latin_cnn.pt", map_location="cpu", weights_only=False)
print(ckpt.keys())          # state_dict / classes / width 等
classes = ckpt["classes"]   # 输出类别顺序，与类别索引一一对应
```

> 模型文件与 `../手写识别训练集/models/` 中同名文件完全一致；`latin_ensemble.json`、`eval_*.json` 为融合权重与完整测试集评估记录。
