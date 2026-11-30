# epidemic-weekly-collect

新冠及流感疫情周度信息采集技能（WorkBuddy Skill）。

按周从全球 13 个官方疾控/卫生部门渠道采集新冠与流感疫情关键指标——检测阳性率、门急诊就诊人次、定点就诊数、污水监测、变异株构成、多病原排名——并汇总为结构化周报。

数据源与采集口径固化自微信公众号"淡斋达原"《新冠及流感疫情区域汇总》系列周报的参考资料，全部为各国/地区官方一手数据。

## 数据源（13 个官方渠道）

| # | 区域 | 机构 / 报告 | 网址 |
|---|------|------------|------|
| 1 | 中国大陆 | 中国疾控中心 · 全国急性呼吸道传染病哨点监测 | https://www.chinacdc.cn/jksj/jksj04_14275/ |
| 2 | 中国香港 | 卫生防护中心 · 2019冠狀病毒病及流感速遞 | https://www.chp.gov.hk/tc/resources/29/100148.html |
| 3 | 中国澳门 | 卫生局 · 流感樣疾病和新冠病毒感染監測 | https://www.ssm.gov.mo/apps1/statistics/... |
| 4 | 中国台湾 | 疾病管制署 · 传染病统计资料查询系统 | https://www.cdc.gov.tw/Category/MPage/iclxC6BjjFmtM1oT54EVuw |
| 5 | 新加坡 | 卫生部 MOH · Weekly Infectious Diseases Bulletin | https://www.cda.gov.sg/resources/weekly-infectious-diseases-bulletin-2026/ |
| 6 | 日本东京 | 东京都传染病信息中心（IDSC） | https://idsc.tmiph.metro.tokyo.lg.jp/ |
| 7 | 韩国 | 疾病管理厅 KDCA | https://dportal.kdca.go.kr/pot/is/st/ari.do |
| 8 | 美国 | US CDC · 新冠监测页 | https://www.cdc.gov/covid/php/surveillance/index.html |
| 9 | 欧洲整体 | WHO Europe / ECDC · ERVISS | https://erviss.org/ |
| 10 | 英国 | UKHSA · 卫生监测报告入口 | https://www.gov.uk/health-and-social-care/... |
| 11 | 澳大利亚 | 卫生和老年护理部 · ARSR 报告集 | https://www.cdc.gov.au/resources/collections/arsr-2026 |
| 12 | 南非 | NICD · 废水监测 | https://wastewater.nicd.ac.za/ |
| 13 | 加拿大 | 加拿大政府 · NWMP 国家废水监测 | https://www.canada.ca/en/services/health/science-research-data.html |

完整 URL、逐渠道取数方法与注意事项见 [`references/sources.md`](references/sources.md)。

## 技能结构

```
epidemic-weekly-collect/
├── SKILL.md                     # 技能主文件：触发条件 + 5 步采集流程
├── references/
│   └── sources.md               # 13 个渠道的完整清单与逐渠道采集方法
└── assets/
    └── report-template.md       # 周报输出模板（12 区域结构 + 来源引用格式）
```

## 工作流程

1. **确定目标周次** — 统一采用 CCDC 周制（1~52 周），如 W47 = 11.16~11.22。
2. **逐渠道采集** — 按 `references/sources.md` 抓取 13 个来源，记录指标、数值、周次、采集日期、URL。
3. **周次与口径对齐** — 各地区周制不同需换算到同一自然日区间；阳性率 / 门急诊人次 / 人定点 / 污水数据四类口径不可直接横比。
4. **汇总输出** — 按 `assets/report-template.md` 生成分区域周报，文末附来源清单与"未获取项"。
5. **通用纪律** — 禁止编造数值；抓取失败如实标注；官方数据有回溯修正，注明采集日期。

## 安装

将本目录复制到 `~/.workbuddy/skills/`（用户级）即可被 WorkBuddy 自动识别，触发词：采集疫情数据 / 整理新冠流感周报 / 查询某地区某周疫情指标。

## 已知要点

- 滞后发布：澳大利亚约 2~3 周、韩国毒株数据按期间更新、美国 CDC 周制滞后约 1 周。
- 回溯修正：美国 CDC、香港污水数据等会小幅修正，报告以采集当日页面为准。
- 部分来源为交互式查询系统（台湾 CDC）或仪表板（南非 NICD），自动化抓取可能需要浏览器方案兜底。

## 许可

数据版权归各官方机构所有；技能文档仅供信息采集流程参考。
