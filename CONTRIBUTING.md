# 投稿与添加说明

## 方式一：Pull Request

1. Fork 本仓库；
2. 将图标文件放入 `icons/` 目录；
3. 在 `icons.json` 的 `icons` 数组中新增一条记录：

```json
{
    "name": "图标名",
    "url": "https://raw.githubusercontent.com/rayyugz/emby-icon/main/icons/Your_Icon.gif"
}
```

4. 提交 Pull Request 并简要说明图标来源与用途。

## 方式二：Issue 提交

可以直接在本仓库新建 Issue，上传图标文件并备注期望的名称。

## 图标规格

- **动态版**：GIF（`GIF89a`），推荐 `192 × 192 px` 左右，循环播放，体积尽量 `< 1 MB`；
- **静态版**：PNG，推荐 `256 × 256 px`；
- **首帧要求**：动态图第一帧需为完整 logo，以兼容不支持动画的客户端；
- **命名规范**：展示名把区分信息放前面（客户端每格仅显示约 4 字宽）；文件名只用英文、数字和下划线，例如 `Server_Pixel.gif`、`Server_Pixel_static.png`。
