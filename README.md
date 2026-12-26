# XiScape 电脑版插件库

75 个插件，涵盖 17 类用途。在电脑版点「插件库」，搜索名称或用途，下载并预览后选择安装。

对话插件按需向你选定的模型提供文本指令，可能产生模型费用。本地工具使用词典或公开数据表，安装后无需模型即可运行。简繁转换逐字处理，拼音显示候选读音，货币查询只提供代码。

## 来源与校验

每项保留原始文件及固定版本来源。客户端校验目录和条目的 Ed25519 签名，并核对原件大小和 SHA-256。仓库中只有文本和数据，不加载远程可执行代码。校验不能保证模型输出正确，请避免粘贴敏感信息。

各原件按对应的上游许可分发。地区和货币名称还适用 [Unicode 数据许可](licenses/LICENSE-tool-unicode.txt)。

| 分类 | 插件 | 用途 | 固定版本来源 | 许可 |
| --- | --- | --- | --- | --- |
| 写作翻译 | 中文长文摘要 | 先用一句话点明主旨，再按论点压缩原文。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/chinese_article_summary/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 本地工具 | 简体转繁体 | 逐字转换简体中文，保留原有标点和换行。多义字取首选字形，不按词义区分。 | [OpenCC](https://github.com/BYVoid/OpenCC/blob/553a89715de7a5dabcd5706b8987179e7fe82eec/data/dictionary/STCharacters.txt) | [Apache-2.0](licenses/LICENSE-tool-opencc.txt) |
| 学习教育 | 知识闪卡 | 从笔记中挑出重要概念，整理成一问一答的复习卡片。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/create_flash_cards/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 市场营销 | 产品起名 | 结合受众和品牌风格，给出 5 个名字与取名理由。 | [Pawel Huryn](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-marketing-growth/skills/product-name/SKILL.md) | [MIT](licenses/LICENSE-pm.txt) |
| 效率办公 | 会议纪要 | 从会议记录中整理决议、负责人、截止日期和后续行动。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/summarize_meeting/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 本地工具 | 繁体转简体 | 将繁体字逐字转为简体，保留原有标点和换行。多义字取首选字形。 | [OpenCC](https://github.com/BYVoid/OpenCC/blob/553a89715de7a5dabcd5706b8987179e7fe82eec/data/dictionary/TSCharacters.txt) | [Apache-2.0](licenses/LICENSE-tool-opencc.txt) |
| 学习教育 | 自测出题 | 按学习目标和年级出复习题，留出答题位置。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/create_quiz/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 市场营销 | 低预算推广 | 策划 5 个推广创意，列出渠道、核心文案和省钱思路。 | [Pawel Huryn](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-marketing-growth/skills/marketing-ideas/SKILL.md) | [MIT](licenses/LICENSE-pm.txt) |
| 编程开发 | 中文代码评审 | 按严重程度列出代码问题、位置和修正建议。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/chinese_code_review/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 本地工具 | 汉字查拼音 | 输入汉字或短文，查看带声调的逐字拼音和多音字候选读音。 | [pinyin-data](https://github.com/mozillazg/pinyin-data/blob/5294a278fbb187bd8fe966b7e83151e0416f22b3/pinyin.txt) | [MIT](licenses/LICENSE-tool-pinyin.txt) |
| 学习教育 | 答题点评 | 给出参考答案和得分，解释哪些地方答对了、哪些还需加强。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/analyze_answers/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 市场营销 | 卖点文案 | 针对不同客群，把产品优势写成推广、销售或新手引导文案。 | [Pawel Huryn](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-marketing-growth/skills/value-prop-statements/SKILL.md) | [MIT](licenses/LICENSE-pm.txt) |
| 视觉设计 | 绘画提示词 | 把创意写成包含构图、情绪和风格的画面描述。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/create_art_prompt/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 本地工具 | 表情与短码 | 输入表情、英文关键词或 GitHub 短码，查找可复制的 Emoji 和别名。 | [GitHub · gemoji](https://github.com/github/gemoji/blob/fadaeaf1f1a9be82b321316a6c5502e43138b2f6/db/emoji.json) | [MIT](licenses/LICENSE-tool-emoji.txt) |
| 学习教育 | 五词助记 | 按原顺序把五个词串成五个好记的短句，保留原始拼写。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/create_mnemonic_phrases/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 市场营销 | 品牌定位 | 比较竞品面向的人群和卖点，找出可突出自身特色的定位。 | [Pawel Huryn](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-marketing-growth/skills/positioning-ideas/SKILL.md) | [MIT](licenses/LICENSE-pm.txt) |
| 效率办公 | 演示文稿大纲 | 从材料拆出每页标题、核心要点、配图构思及演讲备注。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/create_keynote/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 本地工具 | 国家和地区代码 | 输入中文名称或两位字母代码，查询国家和地区。每行可查一项。 | [umpirsky](https://github.com/umpirsky/country-list/blob/bd490a163ae4709bbe4b54c4f638f24e032828d2/data/zh/country.json) | [MIT](licenses/LICENSE-tool-country.txt) |
| 学习教育 | 数学讲解 | 用通俗语言解释数学概念，结合例题讲解解法。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/explain_math/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 数据分析 | SQL 查询助手 | 根据表结构和业务问题编写查询语句，解释逻辑与验证方法。 | [Pawel Huryn](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-data-analytics/skills/sql-queries/SKILL.md) | [MIT](licenses/LICENSE-pm.txt) |
| 写作翻译 | 英文新闻编译 | 将英文报道改写为中文新闻，处理专有名词和日期。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/chinese_news_translate/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 本地工具 | 货币代码 | 按中文名称或三位字母代码查找货币，含历史币种。支持逐行查询，不含汇率。 | [umpirsky](https://github.com/umpirsky/currency-list/blob/4ab0b8244b44aa41fc859809e90d6e9fe00ae59e/data/zh/currency.json) | [MIT](licenses/LICENSE-tool-currency.txt) |
| 学习教育 | 课堂笔记 | 把带时间码的课程字幕整理为分主题笔记，标明重点出现的时间。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/summarize_lecture/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 数据分析 | 评价情感分析 | 分析好评和差评，归纳不同客群的满意点与改进建议。 | [Pawel Huryn](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-market-research/skills/sentiment-analysis/SKILL.md) | [MIT](licenses/LICENSE-pm.txt) |
| 数据分析 | 文字转 CSV | 提取原文中已有的字段与记录，整理成 CSV 表格文本。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/export_data_as_csv/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 本地工具 | 文件类型查询 | 通过文件名、扩展名或 MIME 类型双向查询。只分析输入的文字，支持逐行查询。 | [jshttp · mime-db](https://github.com/jshttp/mime-db/blob/ba120a7f71bc8ab7d5299e88c0049063239029a7/db.json) | [MIT](licenses/LICENSE-tool-mime.txt) |
| 学术研究 | 学术英文润色 | 保留原意，用正式简明的英文改写论文段落，列出修改内容。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/improve_academic_writing/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 数据分析 | 北极星指标 | 选择一个最能反映用户价值的核心指标，拆成可跟踪的驱动因素。 | [Pawel Huryn](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-marketing-growth/skills/north-star-metric/SKILL.md) | [MIT](licenses/LICENSE-pm.txt) |
| 音视频创作 | 视频章节 | 读取带时间戳的字幕，整理章节名和起始时间。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/create_video_chapters/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 本地工具 | CSS 颜色转换 | 输入英文色名、HEX 或 RGB 色值，换算颜色并匹配最接近的 CSS 色名。每行一种。 | [CSS Color Names](https://github.com/bahamas10/css-color-names/blob/c41f2d98d6b018226f3505d6e0238bd7e2d7e611/css-color-names.json) | [MIT](licenses/LICENSE-tool-color.txt) |
| 学术研究 | 论点可证伪性 | 找出定义含糊的论断，列举能推翻这些论断的观察结果与检验方法。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/check_falsifiability/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 数据分析 | 用户分群 | 从使用行为和需求划分用户群体，比较各组面临的问题。 | [Pawel Huryn](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-market-research/skills/user-segmentation/SKILL.md) | [MIT](licenses/LICENSE-pm.txt) |
| 效率办公 | 商务邮件 | 按收件人、目的和语气拟写邮件或回复。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/create_formal_email/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 学术研究 | 参考资料提取 | 提取材料中提到的书籍、论文及艺术作品，最多列出 20 条。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/extract_references/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 项目协作 | 迭代排期 | 按团队可用时间估算工作量，安排任务顺序、依赖和预留时间。 | [Pawel Huryn](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-execution/skills/sprint-plan/SKILL.md) | [MIT](licenses/LICENSE-pm.txt) |
| 文学创作 | 古诗词赏析 | 逐句解读诗词，分析意象、用典与韵律。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/chinese_poetry_analysis/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 学术研究 | 会议摘要评审 | 按会议主题和听众审阅演讲摘要，指出优点、缺漏和修改方向。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/analyze_cfp_submission/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 项目协作 | 团队复盘 | 把团队反馈归纳成主题，列出下一轮的负责人、期限与改进指标。 | [Pawel Huryn](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-execution/skills/retro/SKILL.md) | [MIT](licenses/LICENSE-pm.txt) |
| 写作翻译 | 文稿润色 | 保留原意和语言，让行文连贯自然。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/improve_writing/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 生活助手 | 四象限待办 | 用紧急性和重要性整理待办，给出本周优先安排。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/eisenhower_matrix/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 项目协作 | 跨部门沟通计划 | 按影响力和关注度梳理项目参与方，安排沟通内容、渠道与频率。 | [Pawel Huryn](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-execution/skills/stakeholder-map/SKILL.md) | [MIT](licenses/LICENSE-pm.txt) |
| 编程开发 | HTTP 错误解读 | 读脱敏的 4xx 响应，列出判断依据与下一步检查。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/explain_http_error/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 生活助手 | 日常活动回顾 | 从日记或聊天记录中梳理当天的主要活动与联系。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/extract_main_activities/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 项目协作 | 验收测试用例 | 把功能要求写成含前置条件、操作步骤和预期结果的测试用例。 | [Pawel Huryn](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-execution/skills/test-scenarios/SKILL.md) | [MIT](licenses/LICENSE-pm.txt) |
| 视觉设计 | 标志设计描述 | 为品牌构思简洁的矢量标志，输出图像生成用的文字描述。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/create_logo/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 生活助手 | 教程步骤整理 | 把教程字幕整理成有序步骤，保留原有的注意事项。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/extract_instructions/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 产品管理 | 用户访谈提纲 | 围绕用户过去的真实经历设计开放式问题，附追问和记录模板。 | [Pawel Huryn](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-product-discovery/skills/interview-script/SKILL.md) | [MIT](licenses/LICENSE-pm.txt) |
| 音视频创作 | 播客开场白 | 根据访谈文字提炼嘉宾介绍和本期话题，生成开场串词。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/create_show_intro/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 生活助手 | 手工教程模板 | 把手工项目要求整理成可复用的教程写作模板，明确材料和步骤。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/create_diy/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 产品管理 | 用户故事 | 按用户角色拆解功能需求，为每个场景写出可验证的验收标准。 | [Pawel Huryn](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-execution/skills/user-stories/SKILL.md) | [MIT](licenses/LICENSE-pm.txt) |
| 知识整理 | 笔记元数据 | 为 Markdown 笔记生成标题、别名、标签与 YAML 摘要。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/generate_frontmatter/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 职场成长 | 技术面试练习 | 结合提供的真实经历，准备约 30 秒的技术面试口头回答。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/answer_interview_question/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 产品管理 | 新品需求验证 | 把创业点子转成可验证假设，设计低成本实验与成功标准。 | [Pawel Huryn](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-product-discovery/skills/brainstorm-experiments-new/SKILL.md) | [MIT](licenses/LICENSE-pm.txt) |
| 视觉设计 | Mermaid 流程图 | 把流程或概念转成适合 GitHub 文档的 Mermaid 图表代码。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/create_mermaid_visualization_for_github/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 职场成长 | 演讲稿点评 | 从观点、自我介绍和趣味性三个方面点评讲稿，引用原句说明评分。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/analyze_presentation/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 产品管理 | 新品风险评估 | 从需求、可用性、技术、渠道等八方面梳理假设并提出验证方法。 | [Pawel Huryn](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-product-discovery/skills/identify-assumptions-new/SKILL.md) | [MIT](licenses/LICENSE-pm.txt) |
| 编程开发 | 读懂代码 | 用易懂的语言说明代码、配置和运行结果。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/explain_code/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 职场成长 | 销售对话复盘 | 对照产品定位检查销售沟通方式，找出遗漏的客户需求和改进方向。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/analyze_sales_call/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 产品管理 | 需求优先级 | 按主题整理用户需求，结合目标、工作量和风险推荐优先处理的三项。 | [Pawel Huryn](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-product-discovery/skills/analyze-feature-requests/SKILL.md) | [MIT](licenses/LICENSE-pm.txt) |
| 写作翻译 | 错字校对 | 修正错别字、拼写、标点和语法，只输出校对后的正文。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/fix_typos/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 职场成长 | 行动建议提炼 | 从工作反馈或经验分享中提炼最多 20 条可执行的建议。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/extract_recommendations/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 商业策略 | SWOT 分析 | 梳理内部优势与短板、外部机会与威胁，提出行动建议。 | [Pawel Huryn](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-product-strategy/skills/swot-analysis/SKILL.md) | [MIT](licenses/LICENSE-pm.txt) |
| 效率办公 | 清理断行 | 修复从 PDF 等复制出来的异常换行和段落，保留原有措辞。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/clean_text/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 商业策略 | 商业模式画布 | 用九个模块梳理客户、渠道、合作伙伴、成本和收入来源。 | [Pawel Huryn](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-product-strategy/skills/business-model/SKILL.md) | [MIT](licenses/LICENSE-pm.txt) |
| 效率办公 | 转为 Markdown | 保留正文、列表、链接和代码，整理为 Markdown 格式。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/convert_to_markdown/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 商业策略 | 增长路径比较 | 用安索夫矩阵比较深耕现有市场、开拓新客群、开发新品等路径。 | [Pawel Huryn](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-product-strategy/skills/ansoff-matrix/SKILL.md) | [MIT](licenses/LICENSE-pm.txt) |
| 知识整理 | 自动打标签 | 抽取主题和关键词，返回一行去重标签。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/create_tags/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 商业策略 | 收费模式设计 | 比较多种收费方式的适用人群与风险，设计付费意愿验证实验。 | [Pawel Huryn](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-product-strategy/skills/monetization-strategy/SKILL.md) | [MIT](licenses/LICENSE-pm.txt) |
| 编程开发 | Git 提交摘要 | 从粘贴的 diff 生成规范化提交标题与改动清单。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/summarize_git_diff/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 编程开发 | PR 说明 | 按变更、影响范围和测试计划起草合并请求说明。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/write_pull-request/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 知识整理 | 提示词解读 | 把长提示词浓缩成用途、做法和预期输出。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/summarize_prompt/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 文学创作 | 桌游角色卡 | 为奇幻桌游生成 NPC 的背景、动机、属性和说话习惯。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/create_npc/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 写作翻译 | 周报短讯 | 把一篇材料压缩为带标题的简短通讯，突出核心事实。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/create_newsletter_entry/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 知识整理 | 信息来源清单 | 从文章中整理来源网站、项目和机构链接并去重。 | [Fabric](https://github.com/danielmiessler/Fabric/blob/b45ee9aea3a5583f789d57e31a7dc9409ba4c12a/data/patterns/extract_domains/system.md) | [MIT](licenses/LICENSE-f.txt) |
| 视觉设计 | 前端界面设计 | 按产品需求设计配色、字体和布局，提供实现建议。 | [Anthropic](https://github.com/anthropics/skills/blob/719bc4d770751e89b8937629f83a2f87bcdef070/skills/frontend-design/SKILL.md) | [Apache-2.0](licenses/LICENSE-anthropic.txt) |
