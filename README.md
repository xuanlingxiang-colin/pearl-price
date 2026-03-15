# 💎 Pearl Price - 珍珠价格参考系统

专业的珍珠价格参考与市场分析系统，为珍珠定制创业提供数据支持和商业洞察。

## 功能特点

- 📊 实时价格曲线（支持多选珍珠类型）
- 💰 价格对比表格（支持筛选/导出）
- 🔥 商机发现（热销款式/新款趋势）
- 📰 行业新闻聚合
- 📱 响应式设计（PC/移动端）

## 技术栈

- HTML5 + CSS3 + JavaScript
- 深海蓝配色方案
- SVG 图表可视化

## 部署

本项目已配置 Vercel 自动部署。

### 自动部署步骤

1. 访问 https://vercel.com/new
2. 点击 **Continue with GitHub** 登录
3. 点击 **Import Project**
4. 选择 **Import Git Repository**
5. 选择此仓库
6. 点击 **Deploy**

部署完成后，Vercel 会自动分配域名（如 `pearl-price.vercel.app`）。

## 本地开发

```bash
# 启动本地服务器
npx http-server -p 8888

# 或使用 Python
python3 -m http.server 8888
```

## 数据更新

价格数据每周日更新，编辑 `index.html` 中的 `priceData` 对象。

## 许可证

MIT License
