[index.html](https://github.com/user-attachments/files/28546169/index.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>上海金山90㎡住宅室内设计深度用户调研问卷</title>
    <style>
        :root {
            --primary-color: #2c3e50;
            --bg-color: #f4f6f8;
            --box-bg: #ffffff;
            --border-color: #e9ecef;
            --female-color: #ff6b81;
            --male-color: #1e90ff;
            --both-color: #6c5ce7;
        }
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans CJK SC", sans-serif;
            background-color: var(--bg-color);
            color: #333;
            line-height: 1.6;
            margin: 0;
            padding: 20px 10px;
        }
        .container {
            max-width: 750px;
            margin: 0 auto;
            background: var(--box-bg);
            padding: 30px 20px;
            border-radius: 8px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
        }
        h1 {
            font-size: 22px;
            text-align: center;
            color: var(--primary-color);
            margin-bottom: 5px;
        }
        .subtitle {
            text-align: center;
            color: #7f8c8d;
            font-size: 13px;
            margin-bottom: 25px;
        }
        .intro-text {
            background-color: #fdfefe;
            border: 1px dashed #bdc3c7;
            padding: 15px;
            border-radius: 6px;
            font-size: 13px;
            color: #555;
            margin-bottom: 30px;
        }
        h2 {
            font-size: 16px;
            color: #1a252f;
            border-left: 4px solid var(--primary-color);
            padding-left: 10px;
            margin-top: 30px;
            margin-bottom: 15px;
        }
        .survey-box {
            background-color: #f8f9fa;
            border: 1px solid var(--border-color);
            border-radius: 6px;
            padding: 15px;
            margin-bottom: 15px;
        }
        h3 {
            font-size: 14px;
            margin-top: 0;
            margin-bottom: 12px;
            color: #2c3e50;
        }
        .input-group {
            margin-bottom: 15px;
        }
        label {
            display: block;
            font-size: 13.5px;
            margin-bottom: 5px;
            font-weight: 500;
        }
        input[type="text"], input[type="number"], textarea {
            width: 100%;
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 4px;
            box-sizing: border-box;
            font-size: 14px;
        }
        textarea {
            height: 80px;
            resize: vertical;
        }
        
        /* 核心交互：夫妻多选按钮组件 */
        .couple-options {
            display: flex;
            flex-direction: column;
            gap: 10px;
        }
        .option-item {
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: #fff;
            padding: 10px 12px;
            border-radius: 4px;
            border: 1px solid #e2e8f0;
        }
        .option-text {
            font-size: 13.5px;
            flex: 1;
            padding-right: 10px;
        }
        .couple-buttons {
            display: flex;
            gap: 5px;
        }
        .btn-select {
            border: 1px solid #ccc;
            background: #fff;
            padding: 4px 8px;
            font-size: 11px;
            border-radius: 3px;
            cursor: pointer;
            transition: all 0.2s;
        }
        .btn-select.female.active {
            background-color: var(--female-color);
            color: white;
            border-color: var(--female-color);
        }
        .btn-select.male.active {
            background-color: var(--male-color);
            color: white;
            border-color: var(--male-color);
        }
        .btn-select.both.active {
            background-color: var(--both-color);
            color: white;
            border-color: var(--both-color);
        }

        /* 排序组件样式 */
        .sort-container {
            display: flex;
            flex-direction: column;
            gap: 8px;
        }
        .sort-item {
            display: flex;
            align-items: center;
            background: #fff;
            padding: 10px;
            border: 1px solid #e2e8f0;
            border-radius: 4px;
            cursor: pointer;
        }
        .sort-badge {
            width: 24px;
            height: 24px;
            border-radius: 50%;
            background: #edf2f7;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-right: 12px;
            font-size: 12px;
            font-weight: bold;
            color: #718096;
        }
        .sort-item.selected .sort-badge {
            background: var(--primary-color);
            color: white;
        }

        /* 关键词网格 */
        .keyword-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
        }

        /* 表格排版 */
        .app-table {
            width: 100%;
            border-collapse: collapse;
            background: #fff;
        }
        .app-table td {
            border: 1px solid var(--border-color);
            padding: 8px;
        }

        .submit-btn {
            display: block;
            width: 100%;
            padding: 15px;
            background-color: var(--primary-color);
            color: white;
            border: none;
            border-radius: 6px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            margin-top: 30px;
        }
        .submit-btn:hover {
            background-color: #1a252f;
        }

        .result-box {
            margin-top: 30px;
            display: none;
            background: #f1f2f6;
            border: 1px solid #ced4da;
            padding: 20px;
            border-radius: 6px;
        }
        .copy-btn {
            background-color: #2ed573;
            color: white;
            border: none;
            padding: 10px 15px;
            border-radius: 4px;
            cursor: pointer;
            font-weight: bold;
            margin-top: 10px;
        }
    </style>
</head>
<body>

<div class="container">
    <h1>上海金山90㎡住宅室内设计用户调研问卷</h1>
    <div class="subtitle">家庭生命周期 · 空间行为学 · 隐性需求全量挖掘工具</div>

    <div class="intro-text">
        <strong>致业主两位的寄语：</strong><br>
        欢迎进入新家的共创之旅。本线上问卷高度聚焦于<strong>空间的高效利用、实际居住行为、未来生命周期演变以及真实的生活习惯</strong>。请两位根据未来规划共同填写。遇到不同偏好时，可在选项后方分别点选【女方】、【男方】或【双方共识】。
    </div>

    <form id="quizForm">
        <h2>一、 投资预期、项目周期与核心居住价值权衡</h2>
        <div class="survey-box">
            <h3>1. 目标装修总预算与投入倾向：</h3>
            <div class="input-group">
                <label>目标总预算（包含硬装、定制、主材、部分软装与家电，单位：万元）：</label>
                <input type="number" id="budget" placeholder="请输入预算金额">
            </div>
            <label style="margin-top:15px; display:block;">在预算有限的情况下，你们更愿意在哪些部分投入更多预算？（可多选并标记归属）：</label>
            <div class="couple-options" data-q="预算投入倾向">
                <div class="option-item" data-v="隐蔽工程与环保硬装基材">
                    <div class="option-text">隐蔽工程与环保硬装基材（水电路、高标板材、墙面艺术肌理漆等）</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="空间重构与局部改拆">
                    <div class="option-text">空间重构与局部改拆（如砸墙改动、半开放式餐厨、洗手台外置彻底干湿分离）</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="固定全屋定制柜体">
                    <div class="option-text">固定全屋定制柜体（追求极致隐藏式收纳、高颜值隐形门板、衣帽间构筑）</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="舒适度电器与智能化系统">
                    <div class="option-text">舒适度电器与智能化系统（全屋中央空调/地暖/新风、智能控制系统、高端卫浴）</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="移动软装、单品家具与灯具">
                    <div class="option-text">移动软装、单品家具与灯具（中古独凳、设计感沙发、藤编边柜、氛围灯组）</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
            </div>
        </div>

        <div class="survey-box">
            <h3>2. 项目时间节点与周期：</h3>
            <div class="input-group">
                <label>期望开工时间：</label>
                <input type="text" id="time_start" placeholder="例如：2026年10月">
            </div>
            <div class="input-group">
                <label>预计最晚入住时间：</label>
                <input type="text" id="time_end" placeholder="例如：2027年5月">
            </div>
            <label>对于施工周期与节奏的考量：</label>
            <div class="couple-options" data-q="施工节奏偏好">
                <div class="option-item" data-v="希望高效推进，常规周期交付">
                    <div class="option-text">希望高效推进，常规周期交付</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="倾向慢工出细活，可接受拉长周期优化细节">
                    <div class="option-text">倾向慢工出细活，可接受拉长周期以优化细节</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
            </div>
        </div>

        <div class="survey-box">
            <h3>3. 核心居住价值权衡排序（请依次点击选项，系统将自动从1到6生成优先级）：</h3>
            <div class="sort-container" id="valueSort">
                <div class="sort-item" data-v="空间颜值"><div class="sort-badge">-</div><div class="sort-text">空间颜值</div></div>
                <div class="sort-item" data-v="收纳容量"><div class="sort-badge">-</div><div class="sort-text">收纳容量</div></div>
                <div class="sort-item" data-v="居住舒适度"><div class="sort-badge">-</div><div class="sort-text">居住舒适度</div></div>
                <div class="sort-item" data-v="智能化体验"><div class="sort-badge">-</div><div class="sort-text">智能化体验</div></div>
                <div class="sort-item" data-v="预算控制"><div class="sort-badge">-</div><div class="sort-text">预算控制</div></div>
                <div class="sort-item" data-v="后期维护便利性（易清洁度）"><div class="sort-badge">-</div><div class="sort-text">后期维护便利性（易清洁度）</div></div>
            </div>
        </div>

        <h2>二、 家庭生命周期与未来长效演变规划</h2>
        <div class="survey-box">
            <h3>1. 核心居住人员组成分期规划：</h3>
            <div class="couple-options" data-q="家庭生育规划">
                <div class="option-item" data-v="目前仅夫妻居住，3年内暂无生育计划">
                    <div class="option-text">目前仅夫妻两人居住，3年内暂无生育计划</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="2年内有备孕/生育计划，需考虑婴儿床及大量育儿物资收纳">
                    <div class="option-text">2年内有备孕/生育计划，届时需要考虑婴儿床及大量育儿物品收纳</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="3-5年内有生育计划，需考虑学龄前儿童活动与安全性空间">
                    <div class="option-text">3-5年内有生育计划，需考虑学龄前儿童的独立活动与安全性玩具空间</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
            </div>
        </div>

        <div class="survey-box">
            <h3>2. 外部人员/长辈随住频率：</h3>
            <div class="couple-options" data-q="长辈亲友留宿频率">
                <div class="option-item" data-v="父母/亲友偶尔小住（1-2天/季度），需临时客宿">
                    <div class="option-text">父母/亲友偶尔小住（1-2天/季度），仅需临时客宿功能</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="未来父母长期同住带孩子（超半年/年），需独立起居隐私">
                    <div class="option-text">未来父母会长期同住帮忙带孩子（超过半年/年），届时需要独立的起居隐私</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="几乎无外部人员留宿需求，完全服务夫妻日常">
                    <div class="option-text">几乎无外部人员留宿需求，空间完全服务于夫妻日常生活</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
            </div>
        </div>

        <div class="survey-box">
            <h3>3. “毛孩子”共生规划（猫咪）：</h3>
            <div class="input-group">
                <label>现有猫咪数量（只）及未来增养计划：</label>
                <input type="text" id="cats_plan" placeholder="如：目前1只，未来计划再养1只">
            </div>
            <label style="margin-top:10px; display:block;">宠物生活用品及安全规划（可多选标记）：</label>
            <div class="couple-options" data-q="猫咪共生与设施需求">
                <div class="option-item" data-v="有自动猫砂盆/自动喂食机/智能饮水机/猫爬架需求">
                    <div class="option-text">需要引入智能宠物电器（自动砂盆、喂食机、饮水机、爬架等）</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="完全隐藏宠物用品于柜体或阳台区">
                    <div class="option-text">需完全隐藏宠物用品（隐藏于柜体内或特定阳台区）</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="接受用品外置，但需合理的独立动线">
                    <div class="option-text">接受外置，但需合理的独立动线</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="全屋窗户做高标金刚网封窗">
                    <div class="option-text">全屋窗户必须做高标金刚网防猫逃逸封窗</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="全屋面料采用科技布/防抓猫抓皮">
                    <div class="option-text">面料偏好：全屋采用科技布/耐磨防抓猫抓皮</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
            </div>
        </div>

        <h2>三、 局限户型的空间主次与结构取舍</h2>
        <div class="survey-box">
            <h3>1. 主卧起居空间的终极抉择（面宽3.95m的分配）：</h3>
            <div class="couple-options" data-q="主卧结构抉择">
                <div class="option-item" data-v="追求空间的完整与宽阔感，整墙隐形柜">
                    <div class="option-text"><strong>追求空间的完整与宽阔感</strong>：保持主卧大开间的大气、通透与纯粹，衣物收纳采用一字型整墙隐形柜。</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="牺牲一部分开间，轻量隔断强行划出独立步入式衣帽间">
                    <div class="option-text"><strong>牺牲一部分开间，换取独立功能</strong>：愿意退让卧室部分面积，通过轻量化隔断强行划分出一个相对独立的独立步入式衣帽间。</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
            </div>
        </div>

        <div class="survey-box">
            <h3>2. 复合型多点轻办公/学习习惯与点位预留：</h3>
            <div class="couple-options" data-q="办公形式与多点位习惯">
                <div class="option-item" data-v="必须在独立、安静的书房闭门工作">
                    <div class="option-text">必须在独立、安静的书房（如初期的次卧）闭门工作</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="喜欢在餐厅大桌子/中岛台前复合办公">
                    <div class="option-text">喜欢灵活氛围，在餐厅大桌子/中岛台前边喝咖啡边电脑办公（餐厨复合工作区）</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="喜欢窝在客厅沙发、单人椅或地毯上用手提电脑工作">
                    <div class="option-text">喜欢随性氛围，窝在客厅沙发、单人椅或地毯上用手提电脑工作（休闲复合工作区）</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
            </div>
        </div>

        <div class="survey-box">
            <h3>3. 精神载体与日常业余爱好带来的具体空间需求：</h3>
            <div class="couple-options" data-q="兴趣爱好与储物匹配">
                <div class="option-item" data-v="大量书籍收纳需求，需定制视觉焦点的大面积书架">
                    <div class="option-text"><strong>大量书籍收纳需求</strong>：有阅读习惯，需要定制大面积开放式/带玻璃门书架，作为视觉焦点。</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="纯粹的功能性大容量全封闭柜体，储藏箱包健身器械等杂物">
                    <div class="option-text"><strong>纯粹的功能性物件储存</strong>：书不多，更需要大容量全封闭柜体来储藏旅行箱、健身/摄影器材等杂物。</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="空间空旷度预留，需留出至少2mx2m的无家具地面进行健身瑜伽">
                    <div class="option-text"><strong>空旷度预留</strong>：需要留出至少2米×2米的开阔地面（如客厅/次卧），不要堆放固定家具方便瑜伽健身。</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
            </div>
        </div>

        <h2>四、 居住行为与核心空间使用习惯</h2>
        <div class="survey-box">
            <h3>1. 玄关与公共区日常行为量化：</h3>
            <div class="input-group">
                <label>日常出入户每人常穿鞋量（双）：</label>
                <input type="text" id="shoes_num" placeholder="例如：常备4双，长靴2双需特殊高度">
            </div>
            <div class="input-group">
                <label>进门后的第一习惯动作顺序习惯是什么？（如：脱鞋->放包->换外套->洗手）：</label>
                <input type="text" id="entrance_flow" placeholder="请写下你们的入户动作流向">
            </div>
            <label style="margin-top:10px; display:block;">玄关及客厅硬件设施偏好（可多选标记）：</label>
            <div class="couple-options" data-q="玄关客厅硬件偏好">
                <div class="option-item" data-v="玄关需要次净衣外套包袋临时悬挂区">
                    <div class="option-text">玄关处需要：换鞋凳、全身镜、随手件置物区及【次净衣临时悬挂区】</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="客厅倾向使用投影仪（需要大面积留白墙或隐藏式幕布槽）">
                    <div class="option-text">客厅观影倾向使用【投影仪】（需大面积白墙或幕布槽）而非传统大屏电视</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="喜欢模块化可自由组合的轻量沙发，释放局限空间">
                    <div class="option-text">喜欢模块化可自由组合的轻量沙发（便于释放空间）而非传统围合厚重沙发</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
            </div>
        </div>

        <div class="survey-box">
            <h3>2. 理想餐厨形态与理想餐饮行为：</h3>
            <div class="couple-options" data-q="餐厨空间及就餐模式">
                <div class="option-item" data-v="倾向开放式/半开放式厨房（利用玻璃移门保持通透阻隔油烟）">
                    <div class="option-text">希望做开放式/半开放式厨房（利用玻璃移门隔离油烟，视觉上保持放大通透）</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="传统仪式感正餐模式，看重传统大餐桌的凝聚力">
                    <div class="option-text"><strong>传统仪式感正餐</strong>：倾向传统的围坐式大餐桌，专注于正餐饭菜。</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="轻食咖啡与多功能大板桌/中岛台一体化核心，集用餐下午茶办公于一体">
                    <div class="option-text"><strong>轻食咖啡多功能复合</strong>：希望通过“大板桌/中岛台一体化”，集用餐、咖啡吧、工作于一体。</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
            </div>
        </div>

        <div class="survey-box">
            <h3>3. 厨房电器与嵌入式设备精细清单（请勾选确定要引入的设备）：</h3>
            <table class="app-table" id="kitchen_appliances">
                <tr>
                    <td><input type="checkbox" value="嵌入式大容量洗碗机"> 嵌入式洗碗机</td>
                    <td><input type="checkbox" value="嵌入式蒸烤一体机"> 嵌入式蒸烤箱</td>
                    <td><input type="checkbox" value="双开门大冰箱（全平嵌）"> 全平嵌双开门冰箱</td>
                </tr>
                <tr>
                    <td><input type="checkbox" value="集成灶/高端大吸力烟机"> 集成灶/大吸力烟机</td>
                    <td><input type="checkbox" value="垃圾处理器（水槽下）"> 垃圾处理器</td>
                    <td><input type="checkbox" value="前端净水+壁挂管线机"> 净水系统+管线机</td>
                </tr>
                <tr>
                    <td><input type="checkbox" value="专业咖啡机（台面/嵌入）"> 独立/嵌入式咖啡机</td>
                    <td><input type="checkbox" value="厨房凉霸/专用水冷空调"> 厨房凉霸/水冷</td>
                    <td><input type="checkbox" value="常规台面小家电"> 电饭煲微波炉等小家电</td>
                </tr>
            </table>
        </div>

        <div class="survey-box">
            <h3>4. 主卧与次卧起居补充：</h3>
            <div class="couple-options" data-q="卧室起居与私密习惯">
                <div class="option-item" data-v="衣物收纳心理：极致隐藏（全封闭柜门，眼不见为净）">
                    <div class="option-text">衣物收纳：极致隐藏（全封闭无拉手柜门，眼不见为净）</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="主卧需要内置独立的化妆台">
                    <div class="option-text">主卧功能：必须内置女主人独立的化妆台</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="睡眠环境有极致遮光暗槽或加强静音隔音需求">
                    <div class="option-text">睡眠环境：对光线/声音极度敏感（需特殊做极致遮光暗槽、隔音防噪处理）</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="初期次卧兼顾临时客房，采用折叠/轻量家具后期易改成儿童房">
                    <div class="option-text">次卧定义：初期为复合书房客房，采用折叠床/轻量家具，后期易清空改成儿童房</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
            </div>
        </div>

        <h2>五、 收纳心理与全屋智能化家政预设</h2>
        <div class="survey-box">
            <h3>1. 收纳物理心理学与杂物囤积：</h3>
            <div class="couple-options" data-q="全屋收纳物理心理学">
                <div class="option-item" data-v="全屋90%以上柜体隐藏式无拉手，维持极简无机质面层">
                    <div class="option-text">【眼不见为净】：希望全屋柜子做隐藏式无拉手门板，物品全部藏起来。</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="局部展示性收纳，搭配玻璃柜门或特定开放格展示复古物件小藏品">
                    <div class="option-text">【局部展示收纳】：喜欢把精致的杯子、书籍、复古藏品展示出来。</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female"> ... </button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="有大批量囤货习惯（纸巾/个护/清洁剂），需高容量独立家政柜">
                    <div class="option-text">有定期大批量囤货习惯（纸巾、个护、清洁用品），需要大容量独立家政柜</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
            </div>
            <div class="input-group" style="margin-top:15px;">
                <label>大件行李箱及特殊物件收纳清点（如：28寸行李箱2个，有露营装备/运动器材需求）：</label>
                <input type="text" id="luggage_info" placeholder="请盘点大件物品数量与类型">
            </div>
        </div>

        <div class="survey-box">
            <h3>2. 家政清洁与智能环境控制（解放双手原则）：</h3>
            <div class="couple-options" data-q="家政与智能控制管理">
                <div class="option-item" data-v="引入扫地机/洗地机，需专门规划柜体隐藏式基座与独立上下水">
                    <div class="option-text">需要引入扫地机/洗地机，并专门规划隐藏基座和独立自动上下水</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="放弃传统南阳台自然晾晒，习惯使用独立烘干机彻底释放南阳台空间">
                    <div class="option-text">习惯使用独立烘干机，放弃南阳台传统自然晾晒，将其完全释放为休闲绿植区</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
                <div class="option-item" data-v="全屋系统化智能化控制（全屋无主灯、窗帘、新风中央空调联动）">
                    <div class="option-text">倾向全屋智能化（全屋线性无主灯调光、智能窗帘、新风空调设备联动联动控制）</div>
                    <div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div>
                </div>
            </div>
            <div class="input-group" style="margin-top:15px;">
                <label>计划引入的大环境设备（可直接填写，如中央空调、地暖、新风系统、绿米/米家生态）：</label>
                <input type="text" id="hvac_smart_eco" placeholder="例如：中央空调、地暖、倾向米家生态">
            </div>
        </div>

        <h2>六、 审美感受降维：空间体验关键词检索</h2>
        <div class="survey-box">
            <h3>1. 你们希望新家呈现出的【正面视觉与心理感受】（喜欢的词，可多选标记归属）：</h3>
            <div class="keyword-grid couple-options" data-q="偏好的空间体验正向词">
                <div class="option-item" data-v="干净纯粹"><div class="option-text">干净纯粹</div><div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div></div>
                <div class="option-item" data-v="柔和治愈"><div class="option-text">柔和治愈</div><div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div></div>
                <div class="option-item" data-v="宽敞明亮"><div class="option-text">宽敞明亮</div><div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div></div>
                <div class="option-item" data-v="极简克制"><div class="option-text">极简克制</div><div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div></div>
                <div class="option-item" data-v="温润木质"><div class="option-text">温润木质</div><div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div></div>
                <div class="option-item" data-v="有故事感"><div class="option-text">有故事感</div><div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div></div>
                <div class="option-item" data-v="复古精致"><div class="option-text">复古精致</div><div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div></div>
                <div class="option-item" data-v="线条细腻"><div class="option-text">线条细腻</div><div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div></div>
                <div class="option-item" data-v="呼吸感"><div class="option-text">呼吸感</div><div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div></div>
                <div class="option-item" data-v="黄铜腔调"><div class="option-text">黄铜腔调</div><div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div></div>
                <div class="option-item" data-v="慵懒ins感"><div class="option-text">慵懒ins感</div><div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div></div>
                <div class="option-item" data-v="艺术肌理"><div class="option-text">艺术肌理</div><div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div></div>
            </div>
        </div>

        <div class="survey-box">
            <h3>2. 你们希望在新家【彻底避免的视觉与空间感受】（讨厌的词，可多选标记）：</h3>
            <div class="keyword-grid couple-options" data-q="绝对避雷排斥的负向词">
                <div class="option-item" data-v="厚重沉闷"><div class="option-text">厚重沉闷</div><div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div></div>
                <div class="option-item" data-v="冰冷生硬"><div class="option-text">冰冷生硬</div><div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div></div>
                <div class="option-item" data-v="繁复堆砌"><div class="option-text">繁复堆砌</div><div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div></div>
                <div class="option-item" data-v="罗马柱/大雕花"><div class="option-text">罗马柱/大雕花</div><div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div></div>
                <div class="option-item" data-v="亮面大理石"><div class="option-text">亮面大理石</div><div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div></div>
                <div class="option-item" data-v="传统红木感"><div class="option-text">传统红木感</div><div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div></div>
                <div class="option-item" data-v="开放式格子落灰"><div class="option-text">开放式格子落灰</div><div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div></div>
                <div class="option-item" data-v="昏暗压抑"><div class="option-text">昏暗压抑</div><div class="couple-buttons"><button type="button" class="btn-select female">女</button><button type="button" class="btn-select male">男</button><button type="button" class="btn-select both">共识</button></div></div>
            </div>
        </div>

        <h2>七、 隐性需求与开放式补充</h2>
        <div class="survey-box">
            <h3>1. 您认为目前居住环境中，最让您感到不便或无法忍受的痛点是什么？</h3>
            <textarea id="pain_points" placeholder="请畅所欲言描述现居住环境不便的地方（如收纳不足、动线混乱、难清理、厨房油烟等）..."></textarea>
        </div>
        <div class="survey-box">
            <h3>2. 想象中未来新家最治愈、最核心的一个场景画面是怎样的？</h3>
            <textarea id="dream_scene" placeholder="例：午后阳光洒在奶白色地毯上，小猫卧在脚边，自己在中岛台前边冲咖啡边听音乐，先生在后方看书..."></textarea>
        </div>

        <button type="button" class="submit-btn" onclick="generateReport()">完成并生成调研报告报告</button>
    </form>

    <div class="result-box" id="resultContainer">
        <h3 style="color:#27ae60; margin-bottom:10px;">🎉 报告生成成功！请点击下方按钮复制，并直接发回给您的室内设计师：</h3>
        <textarea id="reportTextarea" style="height: 350px; background: #fff;" readonly></textarea>
        <button class="copy-btn" onclick="copyReport()">一键复制报告文本</button>
    </div>
</div>

<script>
    // 交互：夫妻选择按钮点击切换逻辑
    document.querySelectorAll('.btn-select').forEach(btn => {
        btn.addEventListener('click', function() {
            const parent = this.parentElement;
            if (this.classList.contains('both')) {
                // 如果点了“共识”，清除另外两个
                parent.querySelectorAll('.female, .male').forEach(b => b.classList.remove('active'));
                this.classList.toggle('active');
            } else {
                // 如果点了“男”或“女”，清除“共识”
                parent.querySelector('.both').classList.remove('active');
                this.classList.toggle('active');
            }
        });
    });

    // 排序逻辑交互组件
    let currentOrder = 1;
    document.querySelectorAll('.sort-item').forEach(item => {
        item.addEventListener('click', function() {
            if (this.classList.contains('selected')) {
                // 取消选择，重置所有排序
                document.querySelectorAll('.sort-item').forEach(i => {
                    i.classList.remove('selected');
                    i.querySelector('.sort-badge').innerText = '-';
                });
                currentOrder = 1;
            } else {
                this.classList.add('selected');
                this.querySelector('.sort-badge').innerText = currentOrder;
                currentOrder++;
            }
        });
    });

    // 核心：抓取数据生成最终文本框报告
    function generateReport() {
        let report = `===== 上海金山90㎡项目室内设计需求深度调研报告 =====\n\n`;
        
        // 1. 预算与时间
        report += `【一、投资预期与时间节点】\n`;
        report += `- 目标总预算: ${document.getElementById('budget').value || '未填'} 万元\n`;
        report += `- 期望开工时间: ${document.getElementById('time_start').value || '未填'}\n`;
        report += `- 最晚入住时间: ${document.getElementById('time_end').value || '未填'}\n\n`;

        // 2. 价值排序
        report += `【核心居住价值权衡优先级】\n`;
        let sortedItems = Array.from(document.querySelectorAll('.sort-item'))
            .map(i => {
                let num = parseInt(i.querySelector('.sort-badge').innerText);
                return { name: i.getAttribute('data-v'), order: isNaN(num) ? 99 : num };
            })
            .sort((a,b) => a.order - b.order);
        
        sortedItems.forEach(item => {
            if(item.order !== 99) report += `  第${item.order}名: ${item.name}\n`;
        });
        report += `\n`;

        // 3. 收集所有带夫妻归属的联动多选项
        report += `【二、空间行为与核心需求偏好细分】\n`;
        let currentSection = "";
        document.querySelectorAll('.couple-options').forEach(optionsBox => {
            const sectionName = optionsBox.getAttribute('data-q');
            report += `▶ ${sectionName}：\n`;
            
            optionsBox.querySelectorAll('.option-item').forEach(item => {
                let tags = [];
                if(item.querySelector('.female').classList.contains('active')) tags.push("女方偏好");
                if(item.querySelector('.male').classList.contains('active')) tags.push("男方偏好");
                if(item.querySelector('.both').classList.contains('active')) tags.push("双方共识");
                
                if(tags.length > 0) {
                    report += `  - [已选] ${item.getAttribute('data-v')} (${tags.join(' + ')})\n`;
                }
            });
        });
        
        // 4. 输入项文本补完
        report += `\n【三、具体物理量化指标及设备清单】\n`;
        report += `- 宠物状况与长期共生规划: ${document.getElementById('cats_plan').value || '未填'}\n`;
        report += `- 玄关量化出入习惯及鞋履统计: ${document.getElementById('shoes_num').value || '未填'}\n`;
        report += `- 入户动作与功能流线期望: ${document.getElementById('entrance_flow').value || '未填'}\n`;
        report += `- 杂物清点与大件行李仓储件数: ${document.getElementById('luggage_info').value || '未填'}\n`;
        report += `- 预留环境电器(空调地暖)及智能生态体系: ${document.getElementById('hvac_smart_eco').value || '未填'}\n\n`;

        // 5. 厨房电器复选框
        report += `- 确定引入的厨房电器及核心嵌入式设备:\n`;
        document.querySelectorAll('#kitchen_appliances input:checked').forEach(cb => {
            report += `  [√] ${cb.value}\n`;
        });

        // 6. 开放主观问答
        report += `\n【四、空间隐性情绪与痛点洞察】\n`;
        report += `▶ 现居空间最无法忍受的绝对痛点：\n   ${document.getElementById('pain_points').value || '无'}\n`;
        report += `▶ 未来新家最为向往和治愈的核心生活场景画面：\n   ${document.getElementById('dream_scene').value || '无'}\n`;
        
        report += `\n================== 问卷报告结束 ==================`;

        // 呈现结果框
        document.getElementById('reportTextarea').value = report;
        document.getElementById('resultContainer').style.display = 'block';
        document.getElementById('resultContainer').scrollIntoView({ behavior: 'smooth' });
    }

    // 复制功能代码
    function copyReport() {
        const textarea = document.getElementById('reportTextarea');
        textarea.select();
        textarea.setSelectionRange(0, 99999); // 适配移动端
        document.execCommand('copy');
        alert('调研报告已成功复制到剪贴板！可以直接发送给设计师了。');
    }
</script>

</body>
</html>
