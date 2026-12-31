# HL879

一个 879 字节的 Python 机器人操作策略，用带红色通道的合成点云估计物体位置和朝向，再向自建仿真器发出夹爪指令。无需示教数据、模型权重或任务名称。

## V2 仿真视频

[V2 发布页](https://github.com/anu-teams/HL879/releases/tag/v2) 收录以下三段 1080p、30 帧/秒的无声 MP4。

- [五项任务合集 · 2 分 20 秒](https://github.com/anu-teams/HL879/releases/download/v2/HL879-arms-v2.mp4)
- [双臂连续完成转魔方、插笔和排字 · 61 秒](https://github.com/anu-teams/HL879/releases/download/v2/HL879-sequence-v2.mp4)
- [四组 JEPA 排字和扰动恢复 · 30 秒](https://github.com/anu-teams/HL879/releases/download/v2/HL879-spell-four-v2.mp4)

## 文件与用途

| 文件 | 内容 |
| --- | --- |
| [hl879.py](hl879.py) | 最终策略源码，依赖 NumPy。接口为 `play(C, m)` |
| [HL879.zip](HL879.zip) | 仿真评测包，含可读版代码、场景、对照版本、原始结果和复核脚本 |
| [HL879-arms-v2-repro.zip](HL879-arms-v2-repro.zip) | V2 机械臂回放包，含动作记录、观测点云、三维模型、渲染脚本与几何检查报告 |
| [SHA256SUMS](SHA256SUMS) | 源码、两个复现包和三段视频的 SHA-256 校验值 |

## 复现策略评测

用 Python 3.10 解压评测包并进入其中的 HL879 目录，在终端运行以下命令。第一条验证命令检查记录、重放所有失败回合，并从每组抽取一个成功回合。加上 `--full` 可以重跑完整的 72,000 局。

```bash
python -m pip install -r requirements.txt
python -B verify.py --policy hl879
python -B demo.py --version hl879 --task sequence --extra 0.4 --index 0
python -B verify.py --policy hl879 --full --jobs 6
```

| 仿真任务 | 成功局数 | 8 组中最低成功率 |
| --- | ---: | ---: |
| 排列 JEPA 字母积木 | 14,389 / 14,400 | 99.722% |
| 转动魔方一面 | 14,397 / 14,400 | 99.833% |
| 白板笔竖直插杯 | 14,400 / 14,400 | 100% |
| 单只耳机入盒并合盖 | 14,395 / 14,400 | 99.944% |
| 连续执行转魔方、插笔、排字 | 14,389 / 14,400 | 99.778% |

40 组测试共通过 71,970 / 72,000 局，约 99.958%。每组 1,800 局，覆盖常规、换位、压力及五档附加测高噪声。部分噪声档复用开局。测试针对已知物件和预设扰动，无法据此推算真机成功率或新任务表现。

## 复现机械臂回放

解压 V2 回放包后，在其中的 HL879-arms-v2-repro 目录运行。建议使用 Windows、Python 3.10 及支持 OpenGL 3.3 和 4 倍多重采样的显卡，字体和完整检查步骤见包内 README。

```bash
python -m pip install -r requirements.txt
python -B fix_continuity.py
python -B fix_movie.py 0 1 2 3 4 5
python -B fix_join.py
```

V2 根据已选回合的任务事件重建接近、夹取、移送和退让动作，单独做几何检查。879 字节只统计策略源码。仿真器、回放、检测及运行依赖另计。视频用通用机械臂做运动学示意，没有验证真实接触动力学、关节限位或硬件控制，请勿直接驱动真机。
