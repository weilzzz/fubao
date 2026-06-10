# 福宝 Codex 自定义宠物

基于福宝照片制作的清新奶油色写实像素宠物，包含 Codex 所需的 9 组动画状态。

![动作总览](fubao-pet-run/qa/contact-sheet.png)

## 安装

将以下目录中的两个文件：

```text
fubao-pet-run/package/fubao/
├── pet.json
└── spritesheet.webp
```

复制到：

```text
%USERPROFILE%\.codex\pets\fubao\
```

然后在 Codex 宠物面板中选择“福宝”。如果没有立即出现，请重启 Codex。

## 规格

- 图集尺寸：1536 × 1872
- 网格：8 列 × 9 行
- 单帧：192 × 208
- 格式：透明 WebP
- 状态：idle、running-right、running-left、waving、jumping、failed、waiting、running、review

最终图集已通过尺寸、透明通道及透明像素残色检查。
