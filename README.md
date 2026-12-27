# pandas-ecommerce-practice

电商用户与订单数据的 Pandas 分析实战（个人学习项目）。以 2021–2024 年电商用户注册数据与订单交易数据为背景，完成从数据清洗到业务分析的完整流程。

## 内容

| 文件 | 说明 |
| --- | --- |
| `电商实战---pandas阶段个人学习成果检验.ipynb` | 分析 Notebook：数据清洗 → 用户画像 → 销售表现 → 客户价值（RFM 分层）→ 复购与留存 → 渠道与支付 |
| `ecommerce_orders.csv` | 订单表（含 `order_date` 等下单位置字段） |
| `ecommerce_users.csv` | 用户表（含 `register_date` 等注册信息字段） |
| `pandas数据分析结果.xlsx` | 分析结果汇总 |

## 运行

```bash
pip install pandas numpy openpyxl jupyter
jupyter notebook
```

打开 `电商实战---pandas阶段个人学习成果检验.ipynb` 按顺序执行；Notebook 以 `./ecommerce_users.csv`、`./ecommerce_orders.csv` 相对路径读取同目录数据。

## 说明

- 本仓库为个人学习练习，数据仅用于分析练习。
- 仓库 `data-science-personal-practice` 的 `pandas-ecommerce/` 目录包含同样的定稿内容（及更多的可视化、爬虫练习）。
