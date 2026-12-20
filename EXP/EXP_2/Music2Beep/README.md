# Music2Beep

把 MIDI 文件转换为 STM32 蜂鸣器可直接播放的 C 数组（`music_data`）。

## 用法

在本目录（`EXP/EXP_2/Music2Beep/`）运行：

```bash
cargo run -- <输入.mid> [-o <输出.c>]
```

示例：

```bash
cargo run -- ./ハルジオン.mid -o ../BEEP-BEEP/core/src/music_data.c
```

## 参数

- `<输入.mid>`：必填，输入 MIDI 文件路径。
- `-o, --output <输出.c>`：可选，输出 C 文件路径；省略时默认输出到与输入同名的 `.c` 文件。

## 默认策略（classic）

- 多个音符同时发声时取当前最高的活跃音符，保留原有切分细节。
- 过滤低音（`key < 55`），避免蜂鸣器在低频下听不清。
- 输出格式为 `Frequency(Hz) Duration(us)`，直接供 `BEEP-BEEP` 工程使用。

生成后重新编译并烧录 `BEEP-BEEP` 即可播放。
