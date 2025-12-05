[SCL-90心理健康测试.html](https://github.com/user-attachments/files/23961537/SCL-90.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SCL-90心理健康测试 - 专业心理测评</title>
    <style>
        :root {
            --primary: #4a6fa5;
            --primary-light: #6b8cbc;
            --secondary: #6bb5a3;
            --light: #f8f9fa;
            --dark: #343a40;
            --gray: #6c757d;
            --gray-light: #e9ecef;
            --danger: #e74c3c;
            --warning: #f39c12;
            --success: #2ecc71;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', 'Microsoft YaHei', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f5f7fa;
            color: var(--dark);
            line-height: 1.6;
            background-image: linear-gradient(135deg, #f5f7fa 0%, #e4edf5 100%);
            min-height: 100vh;
            padding: 15px;
        }
        
        .container {
            max-width: 1000px;
            margin: 0 auto;
        }
        
        header {
            text-align: center;
            padding: 25px 20px;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            border-radius: 12px;
            margin-bottom: 25px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
            position: relative;
            overflow: hidden;
        }
        
        header::before {
            content: "";
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(255,255,255,0.1);
        }
        
        header h1 {
            font-size: 1.8rem;
            margin-bottom: 8px;
            position: relative;
        }
        
        header .subtitle {
            font-size: 1rem;
            max-width: 90%;
            margin: 0 auto;
            opacity: 0.9;
            position: relative;
            font-weight: 300;
            letter-spacing: 0.3px;
        }
        
        .card {
            background: white;
            border-radius: 12px;
            padding: 25px;
            margin-bottom: 20px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
            transition: all 0.3s ease;
        }
        
        .card:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 18px rgba(0, 0, 0, 0.12);
        }
        
        .card-title {
            color: var(--primary);
            margin-bottom: 18px;
            font-size: 1.4rem;
            border-bottom: 2px solid var(--gray-light);
            padding-bottom: 10px;
            display: flex;
            align-items: center;
        }
        
        .card-title i {
            margin-right: 10px;
        }
        
        .intro-text {
            font-size: 1rem;
            margin-bottom: 20px;
        }
        
        .intro-text ul {
            padding-left: 20px;
            margin: 15px 0;
        }
        
        .intro-text li {
            margin-bottom: 8px;
        }
        
        .btn {
            display: inline-block;
            background: var(--primary);
            color: white;
            padding: 14px 28px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-size: 1rem;
            font-weight: 600;
            transition: all 0.3s ease;
            text-align: center;
            width: 100%;
            max-width: 300px;
        }
        
        .btn:hover {
            background: var(--primary-light);
            transform: translateY(-2px);
            box-shadow: 0 6px 12px rgba(0, 0, 0, 0.15);
        }
        
        .btn-secondary {
            background: var(--secondary);
        }
        
        .btn-secondary:hover {
            background: #5aa392;
        }
        
        .btn-large {
            padding: 16px 32px;
            font-size: 1.1rem;
        }
        
        .btn-center {
            display: block;
            margin: 0 auto;
        }
        
        .hidden {
            display: none;
        }
        
        .progress-container {
            margin: 25px 0;
        }
        
        .progress-bar {
            height: 10px;
            background-color: var(--gray-light);
            border-radius: 5px;
            overflow: hidden;
        }
        
        .progress {
            height: 100%;
            background: linear-gradient(to right, var(--secondary), var(--primary));
            width: 0%;
            transition: width 0.5s ease;
        }
        
        .progress-text {
            text-align: center;
            margin-top: 10px;
            font-weight: 600;
            color: var(--gray);
            font-size: 0.95rem;
        }
        
        .question-container {
            margin-bottom: 25px;
        }
        
        .question-number {
            font-weight: 600;
            color: var(--primary);
            margin-bottom: 8px;
            font-size: 1.1rem;
        }
        
        .question-text {
            font-size: 1.1rem;
            margin-bottom: 20px;
            line-height: 1.5;
        }
        
        .options-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 10px;
        }
        
        .option {
            padding: 14px 10px;
            background: var(--gray-light);
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.2s ease;
            text-align: center;
            font-size: 0.95rem;
            user-select: none;
        }
        
        .option:hover {
            background: var(--primary-light);
            color: white;
        }
        
        .option.selected {
            background: var(--primary);
            color: white;
            transform: scale(1.02);
        }
        
        .navigation {
            display: flex;
            justify-content: space-between;
            margin-top: 30px;
            gap: 15px;
        }
        
        .navigation .btn {
            flex: 1;
            max-width: none;
        }
        
        .results-container {
            text-align: center;
        }
        
        /* 完成时间显示样式 */
        .completion-time {
            background-color: #e8f5e9;
            padding: 15px;
            border-radius: 8px;
            margin: 15px 0 25px 0;
            border-left: 4px solid var(--success);
            text-align: center;
            font-size: 0.95rem;
        }
        
        .completion-time strong {
            color: var(--primary);
            margin-right: 5px;
        }
        
        .total-score-section {
            text-align: center;
            margin: 25px 0;
            padding: 25px;
            background: linear-gradient(135deg, #f8f9fa, #e9ecef);
            border-radius: 12px;
            border: 2px solid var(--primary-light);
        }
        
        .total-score-title {
            font-size: 1.5rem;
            color: var(--primary);
            margin-bottom: 20px;
            font-weight: 600;
        }
        
        .score-display {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 30px;
            margin-bottom: 15px;
        }
        
        .score-item {
            text-align: center;
            min-width: 130px;
        }
        
        .score-value {
            font-size: 2.5rem;
            font-weight: bold;
            color: var(--primary);
            margin: 8px 0;
        }
        
        .score-label {
            font-size: 1rem;
            color: var(--gray);
            font-weight: 500;
        }
        
        .factor-table-container {
            overflow-x: auto;
            margin: 25px 0;
            border-radius: 8px;
            border: 1px solid var(--gray-light);
        }
        
        .factor-table {
            width: 100%;
            border-collapse: collapse;
            min-width: 600px;
        }
        
        .factor-table th {
            background-color: var(--primary);
            color: white;
            padding: 14px;
            text-align: center;
            font-weight: 600;
            font-size: 0.95rem;
        }
        
        .factor-table td {
            padding: 14px;
            text-align: center;
            border-bottom: 1px solid var(--gray-light);
            font-size: 0.95rem;
        }
        
        .factor-table tr:nth-child(even) {
            background-color: #f8f9fa;
        }
        
        .level-tag {
            display: inline-block;
            padding: 6px 14px;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 600;
        }
        
        .level-slight {
            background-color: #d4edda;
            color: #155724;
        }
        
        .level-mild {
            background-color: #fff3cd;
            color: #856404;
        }
        
        .level-moderate {
            background-color: #ffeaa7;
            color: #e17055;
        }
        
        .level-severe {
            background-color: #ffeaa7;
            color: #d63031;
        }
        
        .factor-explanation {
            background-color: #f8f9fa;
            padding: 20px;
            border-radius: 10px;
            margin: 18px 0;
            text-align: left;
            border-left: 4px solid var(--primary);
        }
        
        .factor-explanation-title {
            font-size: 1.15rem;
            color: var(--primary);
            margin-bottom: 12px;
            display: flex;
            align-items: center;
            flex-wrap: wrap;
            gap: 10px;
        }
        
        .factor-explanation p {
            margin-bottom: 10px;
            text-align: left;
            line-height: 1.6;
        }
        
        /* 重要提示样式（移动到温馨提醒之前） */
        .important-notice {
            background-color: #fff3cd;
            border-left: 4px solid #ffc107;
            padding: 20px;
            margin: 25px 0;
            border-radius: 8px;
            text-align: left;
        }
        
        .important-notice h3 {
            margin-bottom: 10px;
            color: #856404;
            font-size: 1.2rem;
        }
        
        .important-notice p {
            line-height: 1.6;
        }
        
        .warm-reminder {
            background: linear-gradient(135deg, #e3f2fd, #f3e5f5);
            padding: 25px;
            border-radius: 12px;
            margin: 25px 0;
            border-left: 5px solid var(--secondary);
            text-align: left;
        }
        
        .warm-reminder h3 {
            color: var(--primary);
            margin-bottom: 15px;
            font-size: 1.3rem;
            text-align: left;
        }
        
        .warm-reminder p {
            margin-bottom: 15px;
            line-height: 1.7;
            text-align: left;
        }
        
        .grading-standard {
            background-color: #f8f9fa;
            padding: 20px;
            border-radius: 10px;
            margin: 20px 0;
            text-align: left;
            border: 1px solid var(--gray-light);
        }
        
        .grading-standard h4 {
            color: var(--primary);
            margin-bottom: 15px;
            font-size: 1.15rem;
            text-align: left;
        }
        
        .grading-list {
            list-style-type: none;
            margin-bottom: 15px;
        }
        
        .grading-list li {
            margin-bottom: 10px;
            padding-left: 25px;
            position: relative;
            text-align: left;
            line-height: 1.5;
        }
        
        .grading-list li:before {
            content: "●";
            position: absolute;
            left: 0;
            color: var(--primary);
            font-size: 1.2rem;
        }
        
        .explanation-content {
            text-align: left;
        }
        
        .explanation-content strong {
            color: var(--dark);
        }
        
        .no-save-hint {
            background-color: #e3f2fd;
            padding: 15px;
            border-radius: 8px;
            margin: 15px 0;
            text-align: center;
            border: 1px solid #bbdefb;
            font-size: 0.9rem;
        }
        
        .action-buttons {
            display: flex;
            gap: 15px;
            margin-top: 25px;
            flex-wrap: wrap;
        }
        
        .action-buttons .btn {
            flex: 1;
            min-width: 200px;
        }
        
        /* 字体图标替代方案 */
        .icon {
            display: inline-block;
            width: 20px;
            height: 20px;
            margin-right: 10px;
            background-color: var(--primary);
            color: white;
            text-align: center;
            line-height: 20px;
            border-radius: 50%;
            font-weight: bold;
            font-size: 12px;
        }
        
        .icon-info::before { content: "i"; }
        .icon-list::before { content: "L"; }
        .icon-chart::before { content: "C"; }
        .icon-medical::before { content: "M"; }
        .icon-heart::before { content: "♥"; }
        .icon-ruler::before { content: "R"; }
        .icon-warning::before { content: "!"; }
        .icon-stethoscope::before { content: "S"; }
        .icon-clock::before { content: "⏱"; }
        
        @media (max-width: 768px) {
            .options-container {
                grid-template-columns: 1fr;
            }
            
            .navigation {
                flex-direction: column;
            }
            
            .score-display {
                flex-direction: column;
                gap: 20px;
            }
            
            .score-item {
                min-width: auto;
            }
            
            .action-buttons {
                flex-direction: column;
            }
            
            .action-buttons .btn {
                min-width: 100%;
            }
            
            .factor-explanation-title {
                flex-direction: column;
                align-items: flex-start;
                gap: 8px;
            }
        }
        
        @media (max-width: 480px) {
            header h1 {
                font-size: 1.5rem;
            }
            
            header .subtitle {
                font-size: 0.9rem;
            }
            
            .card {
                padding: 20px;
            }
            
            .card-title {
                font-size: 1.3rem;
            }
            
            .score-value {
                font-size: 2rem;
            }
            
            .total-score-title {
                font-size: 1.3rem;
            }
        }
        
        /* 打印优化 */
        @media print {
            .btn, .navigation, .progress-container {
                display: none !important;
            }
            
            .card {
                box-shadow: none;
                border: 1px solid #ddd;
            }
            
            .warm-reminder {
                background: white;
                border: 1px solid #ddd;
            }
            
            .completion-time {
                background: white;
                border: 1px solid #ddd;
            }
            
            .important-notice {
                background: white;
                border: 1px solid #ddd;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>SCL-90心理健康测试</h1>
            <div class="subtitle">专业症状自评量表 | 全面评估您的心理健康状况</div>
        </header>
        
        <div id="intro-card" class="card">
            <h2 class="card-title"><span class="icon icon-info"></span>测试说明</h2>
            <div class="intro-text">
                <p>SCL-90（症状自评量表）是世界上最著名的心理健康测试量表之一，本测验共90个自我评定项目，包含较广泛的精神病症状学内容，从感觉、情感、思维、意识、行为直至生活习惯、人际关系、饮食睡眠等，均有涉及。</p>
                <p><strong>测试要求：</strong></p>
                <ul>
                    <li>请根据您<strong>最近一周</strong>的实际感觉作答</li>
                    <li>测试共90题，大约需要15-20分钟完成</li>
                    <li>请选择一个最符合您实际情况的选项</li>
                    <li><strong>隐私保护：</strong>所有数据仅在本次会话中有效，关闭页面后自动清除</li>
                </ul>
                <div class="no-save-hint">
                    <p><strong>隐私保护说明：</strong>本测试不保存任何数据到您的设备，测试结果仅在当前页面显示，关闭页面后所有数据自动清除。</p>
                </div>
            </div>
            <button id="start-btn" class="btn btn-large btn-center">开始测试</button>
        </div>
        
        <div id="test-card" class="card hidden">
            <h2 class="card-title"><span class="icon icon-list"></span>SCL-90心理健康测试</h2>
            
            <div class="no-save-hint">
                <p><strong>注意：</strong>测试数据不会自动保存，请一次性完成所有90道题目</p>
            </div>
            
            <div class="progress-container">
                <div class="progress-bar">
                    <div class="progress" id="progress-bar"></div>
                </div>
                <div class="progress-text" id="progress-text">第1题 / 共90题</div>
            </div>
            
            <div class="question-container">
                <div class="question-number" id="question-number">问题 1</div>
                <div class="question-text" id="question-text">头痛</div>
                
                <div class="options-container">
                    <div class="option" data-value="1">从无</div>
                    <div class="option" data-value="2">轻度</div>
                    <div class="option" data-value="3">中度</div>
                    <div class="option" data-value="4">偏重</div>
                    <div class="option" data-value="5">严重</div>
                </div>
            </div>
            
            <div class="navigation">
                <button id="prev-btn" class="btn btn-secondary">上一题</button>
                <button id="next-btn" class="btn">下一题</button>
            </div>
        </div>
        
        <div id="results-card" class="card hidden">
            <div class="results-container">
                <!-- 完成时间显示 -->
                <div class="completion-time">
                    <span class="icon icon-clock"></span>
                    <strong>测评完成时间：</strong><span id="completion-time">--</span>
                </div>
                
                <div class="total-score-section">
                    <div class="total-score-title">您的SCL-90测试结果</div>
                    <div class="score-display">
                        <div class="score-item">
                            <div class="score-value" id="total-score">0</div>
                            <div class="score-label">总分</div>
                        </div>
                        <div class="score-item">
                            <div class="score-value" id="average-score">0</div>
                            <div class="score-label">单项平均分</div>
                        </div>
                    </div>
                </div>
                
                <h2 class="card-title"><span class="icon icon-chart"></span>各因子得分及测试情况</h2>
                <div class="factor-table-container">
                    <table class="factor-table">
                        <thead>
                            <tr>
                                <th>因子名称</th>
                                <th>总分</th>
                                <th>平均分</th>
                                <th>测试情况</th>
                            </tr>
                        </thead>
                        <tbody id="factor-table-body"></tbody>
                    </table>
                </div>
                
                <h2 class="card-title"><span class="icon icon-medical"></span>因子解释与说明</h2>
                <div id="factor-explanations"></div>
                
                <div class="grading-standard">
                    <h4><span class="icon icon-ruler"></span> 测试情况分级标准</h4>
                    <ul class="grading-list">
                        <li><strong>有点：</strong>平均分1.0-2.0分，症状轻微或偶尔出现</li>
                        <li><strong>轻微：</strong>平均分2.0-3.0分，症状明显但不影响日常生活</li>
                        <li><strong>中度：</strong>平均分3.0-4.0分，症状明显且对日常生活有一定影响</li>
                        <li><strong>重度：</strong>平均分4.0-5.0分，症状严重且明显影响日常生活</li>
                    </ul>
                    <p style="margin-top: 15px; font-style: italic;">
                        按中国常模结果，如果您的SCL90总分超过160分，单项均分超过2分就应作进一步检查，标准分为大于200分说明你有很明显的心理问题，可求助于心理咨询，大于250分则比较严重，需要作医学上的详细检查，很可能要做针对性的心理治疗或在医生的指导下服药。
                    </p>
                </div>
                
                <!-- 重要提示（移动到温馨提醒之前） -->
                <div class="important-notice">
                    <h3><span class="icon icon-warning"></span> 重要提示</h3>
                    <p>本测试结果仅供参考，不能作为临床诊断的依据。SCL-90量表是一种自评工具，其结果是基于您的主观感受，不能替代专业心理医生的诊断。如果您对自己的心理健康状况有任何担忧，请务必咨询专业心理健康服务提供者。</p>
                </div>
                
                <div class="warm-reminder">
                    <h3><span class="icon icon-heart"></span> 给亲爱的你</h3>
                    <p>请用从容的心态来看待本次测试。无论分数如何，请一定记得，我们始终都在你身边。</p>
                    <p>SCL-90 心理健康自评量表涵盖了情绪状态、思维模式、人际关系、生活习惯等多个维度，它就像一面温柔的镜子，能帮你更清晰地看见自己当下的心理状态。需要知道的是，量表得分仅仅是近期心理感受的投射。</p>
                    <p>若某些因子得分较高，或许只是说明你最近在这些方面暂时感受到了压力或困扰，但这绝不等于你存在严重的问题。很多时候，短期的心理波动本就是生活的常态—可能是学习的节奏、工作的挑战，或是人际交往中的小插曲带来的暂时影响。</p>
                    <p>如果你发现自己在多个维度上长期感到不适，不妨多给自己一些关注:试着调整自己的作息规律，找到适合自己的放松方式，或是和信任的人好好倾诉聊聊。倘若情绪已经悄悄影响到了日常生活，且靠自己难以调节，也请不要犹豫，及时寻求专业的心理咨询或帮助，这并不是软弱，而是对自己的负责。</p>
                    <p>要知道，心理健康和身体健康同样重要，而你，本就值得被好好关心与坚定支持。</p>
                </div>
                
                <div class="action-buttons">
                    <button id="restart-btn" class="btn btn-large">重新测试</button>
                    <button id="print-btn" class="btn btn-secondary">打印结果</button>
                </div>
                
                <div class="no-save-hint" style="margin-top: 20px;">
                    <p><strong>提示：</strong>如需保存测试结果，请使用打印功能或截图保存。关闭页面后所有数据将自动清除。</p>
                </div>
            </div>
        </div>
        
        <div class="card" style="margin-top: 30px; text-align: center; font-size: 0.9rem; color: var(--gray);">
            <p>SCL-90心理健康测试 | 本工具仅供个人参考使用</p>
            <p>隐私保护：所有数据仅在当前页面有效，关闭后自动清除</p>
        </div>
    </div>

    <script>
        // 完整的90道题目
        const questions = [
            "头痛",
            "神经过敏，心中不踏实",
            "头脑中有不必要的想法或字句盘旋",
            "头晕或昏倒",
            "对异性的兴趣减退",
            "对旁人责备求全",
            "感到别人能控制您的思想",
            "责怪别人制造麻烦",
            "忘记性大",
            "担心自己的衣饰整齐及仪态的端正",
            "容易烦恼和激动",
            "胸痛",
            "害怕空旷的场所或街道",
            "感到自己的精力下降，活动减慢",
            "想结束自己的生命",
            "能听到旁人听不到的声音",
            "发抖",
            "感到大多数人都不可信任",
            "胃口不好",
            "容易哭泣",
            "同异性相处时感到害羞不自在",
            "感到受骗，中了圈套或有人想抓住您",
            "无缘无故地突然感到害怕",
            "自己不能控制地大发脾气",
            "怕单独出门",
            "经常责怪自己",
            "腰痛",
            "感到难以完成任务",
            "感到孤独",
            "感到苦闷",
            "过分担忧",
            "对事物不感兴趣",
            "感到害怕",
            "您的感情容易受到伤害",
            "旁人能知道您的私下想法",
            "感到别人不理解您、不同情您",
            "感到人们对您不友好，不喜欢您",
            "做事必须做得很慢以保证做得正确",
            "心跳得很厉害",
            "恶心或胃部不舒服",
            "感到比不上他人",
            "肌肉酸痛",
            "感到有人在监视您、谈论您",
            "难以入睡",
            "做事必须反复检查",
            "难以作出决定",
            "怕乘电车、公共汽车、地铁或火车",
            "呼吸有困难",
            "一阵阵发冷或发热",
            "因为感到害怕而避开某些东西、场合或活动",
            "脑子变空了",
            "身体发麻或刺痛",
            "喉咙有梗塞感",
            "感到前途没有希望",
            "不能集中注意力",
            "感到身体的某一部分软弱无力",
            "感到紧张或容易紧张",
            "感到手或脚发重",
            "想到死亡的事",
            "吃得太多",
            "当别人看着您或谈论您时感到不自在",
            "有一些不属于您自己的想法",
            "有想打人或伤害他人的冲动",
            "醒得太早",
            "必须反复洗手、点数目或触摸某些东西",
            "睡得不稳不深",
            "有想摔坏或破坏东西的冲动",
            "有一些别人没有的想法或念头",
            "感到对别人神经过敏",
            "在商店或电影院等人多的地方感到不自在",
            "感到任何事情都很困难",
            "一阵阵恐惧或惊恐",
            "感到在公共场合吃东西很不舒服",
            "经常与人争论",
            "单独一人时神经很紧张",
            "别人对您的成绩没有作出恰当的评价",
            "即使和别人在一起也感到孤单",
            "感到坐立不安心神不定",
            "感到自己没有什么价值",
            "感到熟悉的东西变成陌生或不像是真的",
            "大叫或摔东西",
            "害怕会在公共场合昏倒",
            "感到别人想占您的便宜",
            "为一些有关性的想法而很苦恼",
            "您认为应该因为自己的过错而受到惩罚",
            "感到要很快地把事情做完",
            "感到自己的身体有严重问题",
            "从未感到和其他人很亲近",
            "感到自己有罪",
            "感到自己的脑子有毛病"
        ];

        // 维度定义
        const dimensions = [
            { 
                name: "躯体化", 
                items: [0, 3, 11, 26, 40, 46, 50, 55, 56, 69, 85],
                description: "反映主观的身体不适感，包括心血管、胃肠道、呼吸和其他系统的不适，以及头痛、背痛、肌肉酸痛等躯体症状"
            },
            { 
                name: "强迫症状", 
                items: [1, 2, 8, 9, 16, 28, 37, 43, 44, 53, 62, 64, 77],
                description: "反映那些明知没有必要，但又无法摆脱的无意义的思想、冲动和行为"
            },
            { 
                name: "人际关系敏感", 
                items: [5, 20, 33, 35, 36, 57, 71, 78, 79, 86],
                description: "反映人际交往中的自卑感、心神不宁、明显不自在、以及人际交流中的自我意识、消极期待"
            },
            { 
                name: "抑郁", 
                items: [4, 13, 14, 29, 30, 38, 48, 52, 59, 65, 67, 80, 82, 87, 89],
                description: "反映与临床抑郁症状群相联系的广泛的概念，忧郁苦闷的感情和心境，对生活的兴趣减退，缺乏活动愿望，丧失活动力"
            },
            { 
                name: "焦虑", 
                items: [6, 10, 21, 22, 31, 32, 39, 47, 54, 58, 66, 72, 75, 83],
                description: "反映那些明显与焦虑症状相联系的症状和体验，一般指那些无法静息、神经过敏、紧张以及由此产生的躯体征象"
            },
            { 
                name: "敌对", 
                items: [7, 23, 34, 60, 68, 73, 81],
                description: "反映从思想、感情及行为三个方面来反映敌对的表现，包括厌烦、争论、摔物，直至争斗和不可抑制的冲动爆发"
            },
            { 
                name: "恐怖", 
                items: [12, 24, 45, 49, 61, 70, 74],
                description: "反映对出门旅行、空旷场地、人群、公共场合和交通工具的恐怖，以及社交恐怖等"
            },
            { 
                name: "偏执", 
                items: [17, 41, 63, 76, 84],
                description: "反映投射性思维、敌对、猜疑、关系妄想、被动体验与夸大等偏执性思维的基本特征"
            },
            { 
                name: "精神病性", 
                items: [15, 18, 27, 42, 51, 88],
                description: "反映幻听、思维播散、被控制感、思维被插入等精神分裂样症状"
            },
            { 
                name: "其他", 
                items: [19, 25, 69],
                description: "反映睡眠及饮食情况"
            }
        ];

        // 应用状态
        let currentQuestion = 0;
        let answers = new Array(questions.length).fill(0);
        
        // DOM元素
        const introCard = document.getElementById('intro-card');
        const testCard = document.getElementById('test-card');
        const resultsCard = document.getElementById('results-card');
        const startBtn = document.getElementById('start-btn');
        const prevBtn = document.getElementById('prev-btn');
        const nextBtn = document.getElementById('next-btn');
        const restartBtn = document.getElementById('restart-btn');
        const printBtn = document.getElementById('print-btn');
        const questionNumber = document.getElementById('question-number');
        const questionText = document.getElementById('question-text');
        const progressBar = document.getElementById('progress-bar');
        const progressText = document.getElementById('progress-text');
        const options = document.querySelectorAll('.option');
        const totalScoreEl = document.getElementById('total-score');
        const averageScoreEl = document.getElementById('average-score');
        const factorTableBody = document.getElementById('factor-table-body');
        const factorExplanationsEl = document.getElementById('factor-explanations');
        const completionTimeEl = document.getElementById('completion-time');
        
        // 初始化事件监听
        startBtn.addEventListener('click', startTest);
        prevBtn.addEventListener('click', prevQuestion);
        nextBtn.addEventListener('click', nextQuestion);
        restartBtn.addEventListener('click', restartTest);
        printBtn.addEventListener('click', printResults);
        
        // 为选项添加点击事件
        options.forEach(option => {
            option.addEventListener('click', function() {
                // 移除其他选项的选中状态
                options.forEach(opt => opt.classList.remove('selected'));
                
                // 设置当前选项为选中状态
                this.classList.add('selected');
                
                // 保存答案
                answers[currentQuestion] = parseInt(this.getAttribute('data-value'));
                
                // 启用下一题按钮
                nextBtn.disabled = false;
            });
        });
        
        // 格式化时间显示
        function formatTime(date) {
            const year = date.getFullYear();
            const month = (date.getMonth() + 1).toString().padStart(2, '0');
            const day = date.getDate().toString().padStart(2, '0');
            const hours = date.getHours().toString().padStart(2, '0');
            const minutes = date.getMinutes().toString().padStart(2, '0');
            const seconds = date.getSeconds().toString().padStart(2, '0');
            return `${year}-${month}-${day} ${hours}:${minutes}:${seconds}`;
        }
        
        // 开始测试
        function startTest() {
            introCard.classList.add('hidden');
            testCard.classList.remove('hidden');
            updateQuestion();
        }
        
        // 更新问题显示
        function updateQuestion() {
            questionNumber.textContent = `问题 ${currentQuestion + 1}`;
            questionText.textContent = questions[currentQuestion];
            
            // 更新进度条
            const progress = ((currentQuestion + 1) / questions.length) * 100;
            progressBar.style.width = `${progress}%`;
            progressText.textContent = `第${currentQuestion + 1}题 / 共${questions.length}题`;
            
            // 更新选项状态
            options.forEach(option => {
                option.classList.remove('selected');
                if (parseInt(option.getAttribute('data-value')) === answers[currentQuestion]) {
                    option.classList.add('selected');
                }
            });
            
            // 更新按钮状态
            prevBtn.disabled = currentQuestion === 0;
            nextBtn.disabled = answers[currentQuestion] === 0;
            
            // 如果是最后一题，更改按钮文本
            if (currentQuestion === questions.length - 1) {
                nextBtn.textContent = '完成测试，查看结果';
            } else {
                nextBtn.textContent = '下一题';
            }
        }
        
        // 上一题
        function prevQuestion() {
            if (currentQuestion > 0) {
                currentQuestion--;
                updateQuestion();
            }
        }
        
        // 下一题
        function nextQuestion() {
            if (currentQuestion < questions.length - 1) {
                currentQuestion++;
                updateQuestion();
            } else {
                // 如果是最后一题，显示结果
                showResults();
            }
        }
        
        // 根据平均分获取等级
        function getLevel(avgScore) {
            if (avgScore >= 4.0) return { level: "重度", class: "level-severe" };
            else if (avgScore >= 3.0) return { level: "中度", class: "level-moderate" };
            else if (avgScore >= 2.0) return { level: "轻微", class: "level-mild" };
            else return { level: "有点", class: "level-slight" };
        }
        
        // 显示结果
        function showResults() {
            testCard.classList.add('hidden');
            resultsCard.classList.remove('hidden');
            
            // 显示完成时间
            const now = new Date();
            completionTimeEl.textContent = formatTime(now);
            
            // 计算总分
            const totalScore = answers.reduce((sum, answer) => sum + answer, 0);
            totalScoreEl.textContent = totalScore;
            
            // 计算单项平均分
            const averageScore = (totalScore / questions.length).toFixed(2);
            averageScoreEl.textContent = averageScore;
            
            // 清空表格和解释区域
            factorTableBody.innerHTML = '';
            factorExplanationsEl.innerHTML = '';
            
            // 计算各维度得分并生成表格
            dimensions.forEach(dimension => {
                const dimensionScore = dimension.items.reduce((sum, itemIndex) => sum + answers[itemIndex], 0);
                const avgScore = (dimensionScore / dimension.items.length).toFixed(2);
                const levelInfo = getLevel(parseFloat(avgScore));
                
                // 添加到表格
                const row = document.createElement('tr');
                row.innerHTML = `
                    <td><strong>${dimension.name}</strong></td>
                    <td>${dimensionScore}</td>
                    <td>${avgScore}</td>
                    <td><span class="level-tag ${levelInfo.class}">${levelInfo.level}</span></td>
                `;
                factorTableBody.appendChild(row);
                
                // 生成因子解释
                const explanationDiv = document.createElement('div');
                explanationDiv.className = 'factor-explanation';
                explanationDiv.innerHTML = `
                    <div class="factor-explanation-title">
                        <span class="icon icon-stethoscope"></span> ${dimension.name} <span class="level-tag ${levelInfo.class}">${levelInfo.level}</span>
                    </div>
                    <div class="explanation-content">
                        <p><strong>解释：</strong>${dimension.description}</p>
                        <p><strong>您的得分：</strong>${avgScore}分</p>
                        <p><strong>说明：</strong>${getDimensionExplanation(dimension.name, parseFloat(avgScore))}</p>
                    </div>
                `;
                factorExplanationsEl.appendChild(explanationDiv);
            });
            
            // 滚动到顶部
            window.scrollTo(0, 0);
        }
        
        // 获取维度详细解释
        function getDimensionExplanation(dimensionName, avgScore) {
            let explanation = "";
            
            if (dimensionName === "躯体化") {
                if (avgScore >= 4.0) explanation = "您近期可能有明显的身体不适感，这些症状对日常生活产生了显著影响。";
                else if (avgScore >= 3.0) explanation = "您近期有一些身体不适感，这些症状可能对日常生活产生了一定影响。";
                else if (avgScore >= 2.0) explanation = "您近期有一些轻微的身体不适感，但通常不影响日常生活。";
                else explanation = "您近期的身体不适感较少，身体状况良好。";
            }
            else if (dimensionName === "强迫症状") {
                if (avgScore >= 4.0) explanation = "您可能有明显的强迫思维或行为，这些可能显著干扰您的日常生活。";
                else if (avgScore >= 3.0) explanation = "您有一些强迫思维或行为，这些可能对日常生活产生一定影响。";
                else if (avgScore >= 2.0) explanation = "您偶尔有一些强迫思维或行为，但通常不影响日常生活。";
                else explanation = "您的强迫症状较少，思维和行为较为自由灵活。";
            }
            else if (dimensionName === "人际关系敏感") {
                if (avgScore >= 4.0) explanation = "您在人际交往中可能感到明显的不自在和敏感，这可能显著影响社交功能。";
                else if (avgScore >= 3.0) explanation = "您在人际交往中可能有些敏感，这可能对社交产生一定影响。";
                else if (avgScore >= 2.0) explanation = "您在人际交往中偶尔感到有些不自在，但通常不影响社交。";
                else explanation = "您的人际关系敏感度较低，社交较为自在舒适。";
            }
            else if (dimensionName === "抑郁") {
                if (avgScore >= 4.0) explanation = "您可能有明显的抑郁情绪，这些情绪可能显著影响您的日常生活功能。";
                else if (avgScore >= 3.0) explanation = "您有一些抑郁情绪，这些情绪可能对日常生活产生一定影响。";
                else if (avgScore >= 2.0) explanation = "您偶尔有些情绪低落，但通常不影响日常生活。";
                else explanation = "您的抑郁情绪较少，情绪状态较为积极稳定。";
            }
            else if (dimensionName === "焦虑") {
                if (avgScore >= 4.0) explanation = "您可能有明显的焦虑情绪，这些可能显著影响您的日常生活。";
                else if (avgScore >= 3.0) explanation = "您有一些焦虑情绪，这些可能对日常生活产生一定影响。";
                else if (avgScore >= 2.0) explanation = "您偶尔感到有些焦虑，但通常不影响日常生活。";
                else explanation = "您的焦虑情绪较少，能够较好地应对压力。";
            }
            else if (dimensionName === "敌对") {
                if (avgScore >= 4.0) explanation = "您可能有明显的敌对情绪，这些情绪可能显著影响您的人际关系和日常生活。";
                else if (avgScore >= 3.0) explanation = "您有一些敌对情绪，这些情绪可能对人际关系产生一定影响。";
                else if (avgScore >= 2.0) explanation = "您偶尔有些敌对情绪，但通常能够控制。";
                else explanation = "您的敌对情绪较少，能够较好地控制自己的情绪。";
            }
            else if (dimensionName === "恐怖") {
                if (avgScore >= 4.0) explanation = "您可能有明显的恐怖症状，这些可能显著限制您的活动和日常生活。";
                else if (avgScore >= 3.0) explanation = "您有一些恐怖症状，这些可能对您的活动产生一定限制。";
                else if (avgScore >= 2.0) explanation = "您偶尔有些恐惧感，但通常不影响日常活动。";
                else explanation = "您的恐怖症状较少，能够较好地应对各种情境。";
            }
            else if (dimensionName === "偏执") {
                if (avgScore >= 4.0) explanation = "您可能有明显的偏执思维，这些可能显著影响您的人际关系和判断。";
                else if (avgScore >= 3.0) explanation = "您有一些偏执思维，这些可能对人际关系产生一定影响。";
                else if (avgScore >= 2.0) explanation = "您偶尔有些偏执思维，但通常能够客观看待事物。";
                else explanation = "您的偏执思维较少，能够客观看待他人和情境。";
            }
            else if (dimensionName === "精神病性") {
                if (avgScore >= 4.0) explanation = "您可能有明显的精神病性症状，这些可能显著影响您的思维和感知。";
                else if (avgScore >= 3.0) explanation = "您有一些精神病性症状，建议密切观察并寻求专业评估。";
                else if (avgScore >= 2.0) explanation = "您偶尔有些异常思维或感知，但通常不影响日常生活。";
                else explanation = "您的精神病性症状较少，思维和感知较为清晰。";
            }
            else {
                if (avgScore >= 4.0) explanation = "您的睡眠或饮食问题可能较为明显，显著影响您的身体健康。";
                else if (avgScore >= 3.0) explanation = "您有一些睡眠或饮食问题，可能对身体健康产生一定影响。";
                else if (avgScore >= 2.0) explanation = "您偶尔有些睡眠或饮食方面的困扰，但通常不影响健康。";
                else explanation = "您的睡眠和饮食状况良好。";
            }
            
            return explanation;
        }
        
        // 打印结果
        function printResults() {
            window.print();
        }
        
        // 重新开始测试
        function restartTest() {
            currentQuestion = 0;
            answers = new Array(questions.length).fill(0);
            resultsCard.classList.add('hidden');
            introCard.classList.remove('hidden');
            window.scrollTo(0, 0);
        }
        
        // 初始化
        window.addEventListener('load', function() {
            currentQuestion = 0;
            answers = new Array(questions.length).fill(0);
        });
    </script>
</body>
</html>
