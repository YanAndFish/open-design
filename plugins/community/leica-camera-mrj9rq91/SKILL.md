---
name: leica-camera-cn-design-system
description: 使用 Leica Camera 中国官网设计系统创建或评审网页、营销物料、演示文稿、邮件与表单。
---

# Leica Camera 中国官网设计系统使用说明

## 先读顺序

1. 完整读取 `DESIGN.md`。
2. 完整读取 `BRAND.md`。
3. 从 `brand.json` 取得机器可读的颜色、字体、Logo 与图像路径。
4. 需要实现时读取 `system/variables.css` 与对应产物，不要从预览截图猜 tokens。

## 实施规则

- 默认白色画布、暖黑正文、浅灰功能面；纯黑只用于沉浸影像区。
- 徕卡红只用于 Logo、关键动作和交互反馈，不做大面积铺底。
- 中文标题与正文使用自托管 Noto Sans 300/400/600。
- 主标使用 `logos/header.svg`；不要把活动 KV 或定位图标当作 Logo。
- 优先复用 `imagery/` 中的真实站点摄影；不要生成相机、镜头或摄影师替代图。
- 文案采用“产品全名 + 一句短主张 + 一个动作”，不得虚构指标、价格、人物或推荐语。
- 响应式 Hero 分别使用 3:2、3:4、6:13 构图；移动端必须重新取景。
- 控件必须有可见 hover、active 与 focus，触控目标不小于 44px。

## 输出前检查

- 核对七角色颜色、字体字重、Logo 与图像路径均来自 `brand.json`。
- 搜索并移除 lorem ipsum、通用 SaaS 词、假数字、假人名、假公司与 `href="#"`。
- 检查 360/768/1440/1920px 布局与图片裁切。
- 检查白底、浅灰面、黑色影像段落和红色行动的对比度。
- 运行项目可用的 preview/finalize 流程，并抽样打开浅色 Kit、深色 Kit 与目标产物。

## Provenance

Formalized by Open Design from candidate d8881682-9cea-4f83-a4a7-3637601b9dc3.
