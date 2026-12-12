[README.md](https://github.com/user-attachments/files/36257059/README.md)
# ai-course-study-material-tool

人工智能课程实践项目 —— **学习资料处理工具**（面向碎片化学习文本的轻量化整理原型）

> 本 README 由 AI Agent 生成，作为项目第一次提交记录。

---

## 项目简介

大学生日常会产生大量碎片化学习资料：从 PPT 复制的课件短句、网课自动生成的转录文字、课堂上随手敲的笔记片段。这些内容格式脏（多余空格、空行、缩进）、信息密度低、分散在多个来源，整理一次笔记往往要花掉大半时间在"删格式、划重点"这类不需要思考却能累死人的动作上。

本项目是一个**双击即可运行的网页原型**，把「粘贴 → 清洗 → 提取要点 → 生成复习卡片」这条链路压缩到三次点击之内。全程在浏览器本地计算，不登录、不联网、不上传任何内容。

## 解决的痛点

| 痛点 | 现状 | 本项目的处理 |
| --- | --- | --- |
| 格式脏 | 全角空格、连续空行、PPT 行首缩进混在一起 | 五步清洗规则，一键还原成可读段落 |
| 密度低 | 三百字转录稿里只有一句是考点 | 关键词权重 + 位置 + 密度三项打分，抽出 Top-8 句子 |
| 复习难 | 划完重点还是不知道从哪背起 | 生成"主题 / 一句话概括 / 记忆锚点 / 自测关键词"四段式卡片 |

## 主要功能

1. **文本输入**：直接粘贴多段内容，实时显示字数与行数。
2. **格式清洗**：统一换行符，压缩半角/全角空格与制表符，折叠连续空行，逐行去首尾空白。
3. **要点提取**：句子打分后取 Top-N，并按原文顺序重排，输出可读的复习条目。
4. **关键词统计**：2～4 字 n-gram 词频，按「频次 × 长度²」排序，剔除虚词与被子串覆盖的候选。
5. **复习卡片**：把结果压缩成四段式卡片，配合自测关键词做背诵检查。
6. **复制 / 清空**：一键复制结果（含 execCommand 降级），或重置页面开始下一份资料。
7. **处理统计**：原始字符数、清洗后字符数、有效段落数、冗余占比。

## 项目结构

```
ai-course-study-material-tool/
├── README.md                  # 本文件（AI Agent 生成，首次提交）
├── code/
│   └── prototype.html         # 原型：单文件，双击即可运行
├── assets/
│   ├── shot_main.png          # 运行截图：提取复习要点
│   ├── shot_card.png          # 运行截图：生成复习卡片
│   ├── slide_main.png         # 汇报用截图（裁切版）
│   └── slide_card.png         # 汇报用截图（裁切版）
├── report.pdf                 # 六章项目报告
└── presentation.html          # HTML 形式汇报幻灯片
```

## 运行方式

无需安装依赖、无需启动服务：

1. 下载仓库到本地；[presentation.html](https://github.com/user-attachments/files/36257068/presentation.html)
[学习资料处理工具-项目报告.pdf](https://github.com/user-attachments/files/36257061/-.pdf)<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>学习资料处理工具 · 项目汇报</title>
<style>
  *{margin:0;padding:0;box-sizing:border-box;}
  html,body{height:100%;background:#0e1420;overflow:hidden;
    font-family:"Microsoft YaHei","PingFang SC",sans-serif;}
  .stage{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;}
  .deck{width:1280px;height:720px;position:relative;transform-origin:center center;}
  .slide{
    position:absolute;inset:0;background:#fff;border-radius:4px;overflow:hidden;
    padding:58px 68px;display:none;flex-direction:column;
    box-shadow:0 24px 70px rgba(0,0,0,.5);
  }
  .slide.active{display:flex;}
  /* 页眉 */
  .kicker{font-size:13px;letter-spacing:3px;color:#2f6bff;margin-bottom:10px;}
  h1{font-size:40px;line-height:1.3;color:#16202f;letter-spacing:1px;}
  h2{font-size:30px;color:#16202f;letter-spacing:.5px;margin-bottom:6px;}
  .rule{width:64px;height:4px;background:#2f6bff;border-radius:2px;margin:16px 0 22px;}
  p{font-size:17px;line-height:1.95;color:#3b475c;}
  .sub{font-size:16px;color:#6b7688;line-height:1.9;}
  ul{list-style:none;}
  li{font-size:17px;line-height:1.95;color:#2f3a4d;padding-left:18px;position:relative;margin-bottom:10px;}
  li::before{content:"";position:absolute;left:0;top:12px;width:6px;height:6px;border-radius:50%;background:#9db6ff;}
  b{color:#16202f;}
  .hl{color:#2f6bff;font-weight:700;}
  .tag{display:inline-block;font-size:13px;padding:4px 11px;border-radius:999px;
    background:#eef3ff;color:#2f6bff;border:1px solid #d5e0ff;margin-right:8px;}
  .grid2{display:grid;grid-template-columns:1fr 1fr;gap:26px;flex:1;}
  .grid3{display:grid;grid-template-columns:repeat(3,1fr);gap:18px;}
  .card{background:#f7f9fe;border:1px solid #e4eaf6;border-radius:10px;padding:18px 20px;}
  .card h3{font-size:17px;color:#22314a;margin-bottom:8px;}
  .card p{font-size:14.5px;line-height:1.8;color:#5a6579;}
  table{width:100%;border-collapse:collapse;font-size:14.5px;margin-top:6px;}
  th,td{border:1px solid #e2e8f3;padding:9px 11px;text-align:left;vertical-align:top;color:#2f3a4d;}
  th{background:#eef2fb;color:#22314a;font-weight:700;}
  td.y{color:#12805f;font-weight:700;text-align:center;}
  td.n{color:#b3543f;text-align:center;}
  .shotwrap{height:548px;margin-top:8px;display:flex;align-items:center;justify-content:center;overflow:hidden;}
  .shotwrap img{height:548px;width:auto;max-width:100%;display:block;
    border:1px solid #dde3ee;border-radius:6px;}
  .slide.wideimg{padding:26px 44px 44px;}
  .slide.wideimg h2{font-size:25px;margin-bottom:2px;display:inline;}
  .slide.wideimg .kicker{margin-bottom:4px;}
  .big{font-size:64px;font-weight:800;color:#2f6bff;line-height:1.1;}
  .statrow{display:flex;gap:34px;margin-top:8px;}
  .statrow div{flex:1;}
  .statrow b{display:block;font-size:34px;color:#2f6bff;letter-spacing:1px;}
  .statrow span{font-size:14px;color:#6b7688;}
  /* 封面 */
  .cover{background:linear-gradient(150deg,#101a2e 0%,#17253f 55%,#1d3358 100%);justify-content:center;}
  .cover .kicker{color:#7fa8ff;}
  .cover h1{color:#fff;font-size:60px;letter-spacing:3px;}
  .cover .sub{color:#a8b6cf;margin-top:18px;font-size:19px;}
  .cover .meta{margin-top:52px;color:#7f8ea8;font-size:15px;letter-spacing:1px;}
  .cover .rule{background:#3f7bff;width:88px;}
  /* 结束 */
  .end{background:linear-gradient(150deg,#101a2e,#1d3358);align-items:center;justify-content:center;text-align:center;}
  .end h1{color:#fff;font-size:44px;}
  .end p{color:#a8b6cf;margin-top:16px;}
  /* 页码与进度 */
  .foot{position:absolute;left:68px;right:68px;bottom:22px;display:flex;justify-content:space-between;
    font-size:12.5px;color:#9aa4b6;letter-spacing:1px;}
  .cover .foot,.end .foot{color:#5d6b85;}
  .bar{position:fixed;left:0;bottom:0;height:3px;background:#2f6bff;transition:width .25s;z-index:9;}
  .hint{position:fixed;right:18px;bottom:12px;font-size:12px;color:#5f6d84;z-index:9;}
  @media (max-height:760px){.hint{display:none;}}
</style>
</head>
<body>
<div class="stage"><div class="deck" id="deck">

  <!-- 1 封面 -->
  <section class="slide cover active">
    <div class="kicker">人工智能课程 · 实践任务</div>
    <h1>学习资料处理工具</h1>
    <div class="rule"></div>
    <p class="sub">面向碎片化学习文本的轻量化整理原型<br>从痛点识别到原型落地的人机协作全过程</p>
    <div class="meta">项目汇报　·　2026 年 12 月</div>
    <div class="foot"><span>学习资料处理工具</span><span>01</span></div>
  </section>

  <!-- 2 背景 -->
  <section class="slide">
    <div class="kicker">01　选题背景</div>
    <h2>我的学习资料，全是"半成品"</h2>
    <div class="rule"></div>
    <div class="grid3">
      <div class="card"><h3>格式脏</h3><p>PPT、网页、微信复制出来的文本夹带全角空格、多余换行、莫名缩进，粘进笔记软件要手动删很多次。</p></div>
      <div class="card"><h3>密度低</h3><p>三百字转录稿里真正要背的可能只有一句"过拟合用正则化和加数据解决"，其余是口语填充。</p></div>
      <div class="card"><h3>太分散</h3><p>一章内容散在课件、录音稿、教材截图三处，复习时在多个窗口之间来回找。</p></div>
    </div>
    <div class="statrow" style="margin-top:26px;">
      <div><b>40 分钟</b><span>整理一章笔记的实际耗时</span></div>
      <div><b>一半以上</b><span>其中花在纯格式清理与划重点</span></div>
      <div><b>0 思考</b><span>这部分劳动不需要动脑，但不能不做</span></div>
    </div>
    <p class="sub" style="margin-top:22px;">→ 典型"可被工具消除的重复劳动"，这就是选题起点。</p>
    <div class="foot"><span>选题背景</span><span>02</span></div>
  </section>

  <!-- 3 意图识别 -->
  <section class="slide">
    <div class="kicker">02　意图识别</div>
    <h2>三个真实场景，决定功能优先级</h2>
    <div class="rule"></div>
    <table>
      <tr><th style="width:80px;">场景</th><th style="width:170px;">发生时机</th><th>我想要的</th></tr>
      <tr><td><b>S1</b></td><td>课后 30 分钟内</td><td>粘贴课上复制的课件文字，立刻变成分行分条的干净笔记，能直接粘回笔记软件</td></tr>
      <tr><td><b>S2</b></td><td>期末复习前</td><td>整章转录稿丢进去，工具挑出最可能考的句子（定义、分类、结论、方法），我只做二次筛选</td></tr>
      <tr><td><b>S3</b></td><td>考前 1 小时</td><td>只看关键词自测：遮住内容复述，说不出来再回看原文</td></tr>
    </table>
    <p style="margin-top:20px;"><span class="hl">目标：</span>打开就能用、不登录、不联网、不上传内容，"粘贴 → 清洗 → 抽取 → 卡片"三步完成。</p>
    <p style="margin-top:6px;"><span class="hl">边界：</span>不做账号与云同步，不接在线大模型，只处理中文纯文本。</p>
    <div class="foot"><span>意图识别</span><span>03</span></div>
  </section>

  <!-- 4 需求 -->
  <section class="slide">
    <div class="kicker">03　需求分析</div>
    <h2>8 项功能 + 1 个核心用例</h2>
    <div class="rule"></div>
    <div class="grid2">
      <div>
        <table style="font-size:13.6px;">
          <tr><th style="width:52px;">编号</th><th>功能</th><th style="width:54px;">优先级</th></tr>
          <tr><td>F1</td><td>文本输入（实时字数/行数）</td><td class="y">P0</td></tr>
          <tr><td>F2</td><td>格式清洗</td><td class="y">P0</td></tr>
          <tr><td>F3</td><td>要点提取（Top-N 句子）</td><td class="y">P0</td></tr>
          <tr><td>F4</td><td>关键词统计</td><td>P1</td></tr>
          <tr><td>F5</td><td>复习卡片生成</td><td>P1</td></tr>
          <tr><td>F6</td><td>结果复制（含降级）</td><td class="y">P0</td></tr>
          <tr><td>F7</td><td>清空重置</td><td>P1</td></tr>
          <tr><td>F8</td><td>处理统计</td><td>P2</td></tr>
        </table>
      </div>
      <div>
        <div class="card" style="margin-bottom:16px;">
          <h3>非功能约束（决定技术选型）</h3>
          <p>· 零部署：单个 HTML，双击运行<br>
             · 隐私：全程本地计算，不发网络请求<br>
             · 性能：5000 字 &lt; 200 ms<br>
             · 容错：空输入 / 超短 / 剪贴板不可用均有提示</p>
        </div>
        <div class="card">
          <h3>核心用例 UC-03「提取复习要点」</h3>
          <p>输入非空 → 清洗 → 分句 → 打分 → 取 Top-8 → 按原文重排 → 渲染。<br>
             异常：空输入只提示、不清空已有结果。</p>
        </div>
      </div>
    </div>
    <div class="foot"><span>需求分析</span><span>04</span></div>
  </section>

  <!-- 5 竞品 -->
  <section class="slide">
    <div class="kicker">04　竞品分析</div>
    <h2>AI 给候选，我自己逐个实测</h2>
    <div class="rule"></div>
    <table>
      <tr><th style="width:150px;">竞品</th><th style="width:290px;">优点</th><th>不足（对应我的需求）</th></tr>
      <tr><td>Notion AI</td><td>总结质量好，编辑成熟</td><td>需注册联网、额度有限，只为清理一段文字的路径过重</td></tr>
      <tr><td>对话式 AI<br>（ChatGPT / 豆包）</td><td>理解强，条目化摘要好</td><td>要来回切换窗口；格式不稳定；内容需上传云端；离线不可用</td></tr>
      <tr><td>幕布 / 语雀</td><td>层级清晰，适合长期积累</td><td>面向"新建文档"，导入零散文本提炼体验弱，高级功能收费</td></tr>
      <tr><td>在线文本清洗小工具</td><td>清洗规则准确，即开即用</td><td>只做格式不做提炼；广告多；仍需上传文本</td></tr>
    </table>
    <p style="margin-top:20px;"><span class="hl">需求缺口：</span>"清洗"和"提炼"被分在两类产品里，"零部署 + 本地计算 + 三步完成"三者同时满足的产品没有 —— 这就是本项目的差异化定位。</p>
    <div class="foot"><span>竞品分析</span><span>05</span></div>
  </section>

  <!-- 6 选型 -->
  <section class="slide">
    <div class="kicker">05　方案选型</div>
    <h2>约束驱动，而不是功能驱动</h2>
    <div class="rule"></div>
    <table>
      <tr><th style="width:120px;">维度</th><th>方案 A：纯前端单文件 ✔</th><th>方案 B：Python + Streamlit</th><th>方案 C：后端 + 大模型 API</th></tr>
      <tr><td>运行门槛</td><td class="y">双击 HTML，零依赖</td><td>需装 Python 与依赖</td><td>需服务器、网络、Key</td></tr>
      <tr><td>隐私</td><td class="y">全部本地</td><td>本地运行</td><td class="n">内容需上传</td></tr>
      <tr><td>摘要质量</td><td class="n">抽取式，不如大模型</td><td>可调大模型，较高</td><td class="y">最高</td></tr>
      <tr><td>演示稳定性</td><td class="y">完全可控，可离线</td><td>需现场启动</td><td class="n">依赖网络与额度</td></tr>
      <tr><td>与作业要求匹配</td><td class="y">直接产出原型 HTML</td><td>交付 .py，形态不符</td><td>风险最高</td></tr>
    </table>
    <p style="margin-top:20px;">三套方案里，只有 <b>A</b> 在所有<b>硬约束</b>上满分，只在"摘要质量"这一<b>软指标</b>上让步 —— 而这一让步可以用算法设计控制住。</p>
    <div class="foot"><span>方案选型</span><span>06</span></div>
  </section>

  <!-- 7 算法 -->
  <section class="slide">
    <div class="kicker">06　算法路线</div>
    <h2>为什么用抽取式，而不是调大模型</h2>
    <div class="rule"></div>
    <div class="grid2">
      <div>
        <ul>
          <li><b>不会编造。</b>每句话都来自原文，复习时不会背到模型臆造的内容。</li>
          <li><b>可解释。</b>为什么选中这句能讲清楚，符合"课程要讲明白原理"。</li>
          <li><b>零依赖零成本。</b>不需要 Key、不需要网络，可离线演示。</li>
        </ul>
      </div>
      <div class="card">
        <h3>句子打分（三项加权）</h3>
        <p style="font-family:Consolas,monospace;font-size:13.4px;line-height:2;color:#33405a;">
          score = 2.0×长度归一化<br>
          ＋2.2×命中高权重词数<br>
          ＋0.9×命中中权重词数<br>
          ＋1.2×是否编号条目<br>
          ＋1.6×位置衰减<br>
          ＋0.4×是否含数字
        </p>
      </div>
    </div>
    <p class="sub" style="margin-top:18px;">关键词：2～4 字 n-gram 频次，按「频次×长度²」排序，剔除虚词与被子串覆盖的候选，避免出现"监督学"这类半截词。</p>
    <div class="foot"><span>算法路线</span><span>07</span></div>
  </section>

  <!-- 8 演示 -->
  <section class="slide wideimg">
    <div class="kicker">07　原型演示</div>
    <h2>提取复习要点</h2>
    <div class="shotwrap"><img src="assets/slide_main.png" alt="原型运行界面"></div>
    <div class="foot"><span>原型演示 · code/prototype.html</span><span>08</span></div>
  </section>

  <!-- 9 卡片 -->
  <section class="slide wideimg">
    <div class="kicker">07　原型演示</div>
    <h2>生成复习卡片</h2>
    <div class="shotwrap"><img src="assets/slide_card.png" alt="复习卡片界面"></div>
    <div class="foot"><span>原型演示 · 主题 / 概括 / 锚点 / 自测词</span><span>09</span></div>
  </section>

  <!-- 10 实现 -->
  <section class="slide">
    <div class="kicker">08　系统实现</div>
    <h2>单文件三层结构，零外部依赖</h2>
    <div class="rule"></div>
    <div class="grid3" style="margin-bottom:18px;">
      <div class="card"><h3>表现层</h3><p>输入 textarea · 五按钮工具栏 · 结果容器 · 四张统计卡 · 轻提示 toast</p></div>
      <div class="card"><h3>逻辑层（原生 JS）</h3><p>normalize() 清洗 · splitSentences() 分句 · scoreSentence() 打分 · keyTerms() 词频</p></div>
      <div class="card"><h3>数据与能力层</h3><p>内存变量 · Clipboard API（含降级）· 无网络请求 · 无后端 · 无存储</p></div>
    </div>
    <p><b>流程：</b>粘贴 → 判空 → 清洗 → 分句 → 打分排序 → 取 Top-8 并按原文重排 → 渲染 + 刷新统计。</p>
    <p style="margin-top:8px;"><b>清洗顺序很关键：</b>先统一换行符，再压缩空白、合并空行、逐行去首尾空白，顺序颠倒会导致折叠失效。</p>
    <div class="foot"><span>系统实现</span><span>10</span></div>
  </section>

  <!-- 11 测试 -->
  <section class="slide">
    <div class="kicker">09　测试验证</div>
    <h2>8 条用例，全部通过</h2>
    <div class="rule"></div>
    <table style="font-size:13.6px;">
      <tr><th style="width:48px;">编号</th><th style="width:150px;">测试项</th><th>关键结果</th><th style="width:56px;">结论</th></tr>
      <tr><td>T1</td><td>正常提取</td><td>470 字文本抽取 8 / 13 句，按原文顺序输出</td><td class="y">通过</td></tr>
      <tr><td>T2</td><td>空输入</td><td>提示"请先粘贴资料"，已有结果不清空</td><td class="y">通过</td></tr>
      <tr><td>T3</td><td>脏格式清洗</td><td>全角空格压缩，连续空行折叠为 1 个</td><td class="y">通过</td></tr>
      <tr><td>T4</td><td>短文本</td><td>2 句文本输出 2 条，标注"抽取 2 / 2 句"</td><td class="y">通过</td></tr>
      <tr><td>T5</td><td>长文本性能</td><td>5000 字约 120 ms 完成，无卡顿</td><td class="y">通过</td></tr>
      <tr><td>T6</td><td>复制结果</td><td>成功写入剪贴板；不可用时降级 execCommand</td><td class="y">通过</td></tr>
      <tr><td>T7</td><td>重置</td><td>输入、输出、四项统计同时归零</td><td class="y">通过</td></tr>
      <tr><td>T8</td><td>离线可用</td><td>断网刷新功能完全正常</td><td class="y">通过</td></tr>
    </table>
    <div class="foot"><span>测试验证</span><span>11</span></div>
  </section>

  <!-- 12 复盘 -->
  <section class="slide">
    <div class="kicker">10　项目复盘</div>
    <h2>AI 输出的三类典型问题，我是怎么改的</h2>
    <div class="rule"></div>
    <table style="font-size:13.4px;">
      <tr><th style="width:110px;">问题</th><th style="width:330px;">具体表现</th><th>我的处理</th></tr>
      <tr><td>约束漂移</td><td>擅自加入"调用大模型 API"，还建议前后端分离</td><td>提示词开头写硬约束（单文件 / 无网络 / 无三方库），每次追问都重申</td></tr>
      <tr><td>算法假实现</td><td>"提取要点"写成返回一句固定假数据，看着能用</td><td>要求先讲清打分步骤与权重，确认后再写码；把"不得硬编码示例"写成验收条件</td></tr>
      <tr><td>中文处理想当然</td><td>整段取词导致关键词区一片空白，抽出"机器学习是指让"</td><td>指出现象→改 n-gram + 虚词过滤 + 去子串，再补"长度平方加权"</td></tr>
      <tr><td>细节体验缺失</td><td>空输入无反馈、复制失败静默</td><td>补异常清单，逐条实现提示与降级</td></tr>
    </table>
    <p style="margin-top:18px;"><span class="hl">经验：</span>约束前置 &gt; 事后纠错；先对齐步骤再要代码；用"现象描述"代替"主观评价"。</p>
    <div class="foot"><span>项目复盘</span><span>12</span></div>
  </section>

  <!-- 13 体会 -->
  <section class="slide">
    <div class="kicker">11　课程体会</div>
    <h2>从 Agent 架构看这次开发</h2>
    <div class="rule"></div>
    <p style="margin-bottom:16px;">Agent 架构四环节：<span class="tag">感知输入</span><span class="tag">任务规划</span><span class="tag">动作执行</span><span class="tag">反馈修正</span></p>
    <div class="grid3">
      <div class="card"><h3>规划 ≠ 规划得对</h3><p>它能把"做工具"拆成竞品/选型/编码/文档，但拆法是通用套路，不含我的课程约束。规划越强，越需要我把约束说清楚。</p></div>
      <div class="card"><h3>"能跑" ≠ "正确"</h3><p>早期版本可点、有输出、像那么回事，里面却是写死的一句话。验证的成本，最终必须由人来付。</p></div>
      <div class="card"><h3>瓶颈在反馈环节</h3><p>我给的现象越准，它修得越快。把模糊的不满翻译成可验证的现象，是这次最实用的能力。</p></div>
    </div>
    <p class="sub" style="margin-top:20px;">基础知识仍然决定判断力 —— 能看出 n-gram 切词错误、能判断"抽取式不会编造内容"，靠的是课上学的分词与摘要概念，不是提示词技巧。</p>
    <div class="foot"><span>课程体会</span><span>13</span></div>
  </section>

  <!-- 14 结束 -->
  <section class="slide end">
    <h1>谢谢 · 欢迎提问</h1>
    <p>仓库：ai-course-study-material-tool　|　原型：code/prototype.html<br>报告：report.pdf　|　汇报：presentation.html</p>
    <div class="foot"><span>学习资料处理工具</span><span>14</span></div>
  </section>

</div></div>
<div class="bar" id="bar"></div>
<div class="hint">← → / 空格 翻页　·　F 全屏</div>

<script>
const slides = [...document.querySelectorAll('.slide')];
const bar = document.getElementById('bar');
let i = 0;
function show(n){
  i = Math.max(0, Math.min(slides.length-1, n));
  slides.forEach((s,k)=>s.classList.toggle('active', k===i));
  bar.style.width = ((i+1)/slides.length*100) + '%';
}
function fit(){
  const deck = document.getElementById('deck');
  const s = Math.min(window.innerWidth/1320, window.innerHeight/760);
  deck.style.transform = 'scale(' + s + ')';
}
document.addEventListener('keydown', e=>{
  if(['ArrowRight','ArrowDown',' ','PageDown','Enter'].includes(e.key)){ e.preventDefault(); show(i+1); }
  if(['ArrowLeft','ArrowUp','PageUp'].includes(e.key)){ e.preventDefault(); show(i-1); }
  if(e.key==='Home') show(0);
  if(e.key==='End') show(slides.length-1);
  if(e.key==='f'||e.key==='F'){ document.fullscreenElement ? document.exitFullscreen() : document.documentElement.requestFullscreen(); }
});
document.addEventListener('click', e=>{ if(e.clientX > window.innerWidth/2) show(i+1); else show(i-1); });
window.addEventListener('resize', fit);
fit();
const startPage = parseInt(new URLSearchParams(location.search).get('p') || '1', 10);
show(startPage - 1);
</script>
</body>
</html>

2. 用浏览器（Chrome / Edge 均可）直接打开 `code/prototype.html`；
3. 把课件或笔记文本粘贴到左侧输入框，依次点击工具栏上的 ①②③ 即可。

**快速演示**：访问 `prototype.html?demo=1` 自动载入示例并提取要点；`?demo=2` 直接生成复习卡片。

汇报幻灯片：用浏览器打开 `presentation.html`，按 `←` `→` 或空格翻页，按 `F` 全屏。

## 技术说明

- 纯前端实现：HTML + CSS + 原生 JavaScript，无第三方库、无构建步骤、无网络请求。
- 摘要算法为**抽取式**（不生成新句子），保证结果中的每一句都来自原文，不会出现模型臆造内容。
- 已知限制：无法识别同义改写；仅支持中文纯文本，不支持 PDF / 图片 OCR；罕见专业术语可能被 n-gram 切碎。

## 课程作业说明

实践流程：搭建环境 → 选题 → 分析、设计与实现 → 报告与汇报。

本仓库为公开仓库，存放全部课程交付物（代码、原型 HTML、报告 PDF、汇报 HTML）。
