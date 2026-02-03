<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ママのための「1人時間」確保戦略センター</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Noto Sans JP', sans-serif;
            background-color: #FDFBF7; /* Warm neutral background */
            color: #4A4A4A;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
            height: 300px;
            max-height: 400px;
        }
        @media (min-width: 768px) {
            .chart-container {
                height: 350px;
            }
        }
        .glass-card {
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.5);
        }
        .highlight-text {
            background: linear-gradient(120deg, #E6FFFA 0%, #E6FFFA 100%);
            background-repeat: no-repeat;
            background-size: 100% 40%;
            background-position: 0 88%;
        }
    </style>
    <!-- Chosen Palette: Warm Neutrals & Calming Pastels (Beige #FDFBF7, Sage Green #84A98C, Soft Coral #F2CC8F) -->
    <!-- Application Structure Plan: 
         1. Hero Section: Empathy-first approach, acknowledging the need for a break.
         2. Service Analyzer (Dashboard): Interactive comparison of Public vs. Private services using Charts (Cost & Time). Allows toggling between General and Nagoya-specific data.
         3. True Cost Simulator: A calculator to reveal hidden costs (registration, meals), helping users plan budgets realistically.
         4. Strategy Guide: Accordion/Cards for money-saving tips and hidden cost warnings.
         5. Action Plan (Excel-style): A generated checklist table to kickstart the user's personal research, organizing the chaos of information.
    -->
    <!-- Visualization & Content Choices:
         - Cost Comparison Chart (Bar): To visualize the massive difference between Hourly vs. Daily rates (especially Nagoya's cheap daily rate).
         - Convenience vs. Cost Matrix (Scatter-like concept in grid): To map services based on user priorities.
         - Interactive Table: For the detailed "Excel" checklist.
         - Justification: Users are overwhelmed mothers; visual data (charts) and interactive tools (calculator) reduce cognitive load compared to reading long text.
    -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
</head>
<body class="antialiased min-h-screen flex flex-col">

    <!-- Header -->
    <header class="bg-white shadow-sm sticky top-0 z-50">
        <div class="max-w-6xl mx-auto px-4 py-4 flex justify-between items-center">
            <h1 class="text-xl md:text-2xl font-bold text-gray-700">☕️ Me-Time Strategy Center</h1>
            <nav>
                <button onclick="scrollToSection('simulator')" class="text-sm font-medium text-gray-500 hover:text-gray-800 transition mr-4">コスト計算</button>
                <button onclick="scrollToSection('action-plan')" class="bg-[#84A98C] text-white px-4 py-2 rounded-full text-sm hover:bg-[#6b8c73] transition">リサーチ表</button>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="max-w-4xl mx-auto px-4 py-12 text-center">
        <h2 class="text-3xl md:text-4xl font-bold mb-6 text-gray-800">「ママ」を一時停止して、<br><span class="highlight-text">自分を取り戻す作戦</span>を立てよう。</h2>
        <p class="text-lg text-gray-600 leading-relaxed mb-8">
            育児は24時間365日の重労働。罪悪感を持つ必要はありません。<br>
            行政の格安サービスから民間の柔軟なサポートまで、あなたの状況に最適な「一時預かり」を見つけ出し、<br>
            賢くリフレッシュ時間を確保するための戦略基地です。
        </p>
    </section>

    <!-- Section 1: Service Landscape & Comparison -->
    <section class="max-w-6xl mx-auto px-4 py-8">
        <div class="bg-white rounded-2xl shadow-lg p-6 md:p-8">
            <div class="mb-6">
                <h3 class="text-2xl font-bold text-gray-800 mb-2">📊 サービス徹底比較ダッシュボード</h3>
                <p class="text-gray-600 text-sm md:text-base">
                    一時預かりには大きく分けて「行政（公的）」と「民間」があります。料金だけで選ぶと「予約が取れない」「準備が大変」という落とし穴も。
                    ここでは、一般的な相場と、<span class="font-bold text-[#84A98C]">名古屋市の特例データ</span>を比較して、あなたに合うサービスを可視化します。
                </p>
            </div>

            <!-- Controls -->
            <div class="flex justify-center mb-8 space-x-4">
                <button id="btn-general" class="px-6 py-2 rounded-full bg-gray-200 text-gray-600 font-medium transition hover:bg-gray-300 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-gray-400 active-mode">全国平均 (General)</button>
                <button id="btn-nagoya" class="px-6 py-2 rounded-full bg-white border border-gray-300 text-gray-600 font-medium transition hover:bg-gray-50 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-[#84A98C]">名古屋市版 (Nagoya)</button>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 items-start">
                
                <!-- Chart Area -->
                <div class="flex flex-col space-y-4">
                    <h4 class="text-lg font-bold text-center text-gray-700">利用時間ごとの料金シミュレーション</h4>
                    <div class="bg-gray-50 rounded-xl p-4 border border-gray-100">
                        <div class="chart-container">
                            <canvas id="costChart"></canvas>
                        </div>
                    </div>
                    <p id="chart-caption" class="text-xs text-center text-gray-500 mt-2">
                        ※名古屋市の一時保育（行政）は日額制のため、長時間預けるほどお得になります。
                    </p>
                </div>

                <!-- Info Cards Area -->
                <div class="grid grid-cols-1 gap-4">
                    <!-- Dynamic Content driven by JS -->
                    <div id="service-details" class="space-y-4">
                        <!-- Cards will be injected here -->
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Section 2: True Cost Simulator -->
    <section id="simulator" class="max-w-6xl mx-auto px-4 py-12 bg-[#F2F7F4]">
        <div class="max-w-4xl mx-auto">
            <h3 class="text-2xl font-bold text-gray-800 mb-4 text-center">💰 「見えないコスト」発見シミュレーター</h3>
            <p class="text-gray-600 text-center mb-8">
                表示料金だけを見ていませんか？登録料、給食費、交通費...。<br>
                これらを忘れると「意外と高かった」という結果に。リアルな総額を計算してみましょう。
            </p>

            <div class="bg-white rounded-2xl shadow-xl p-6 md:p-8">
                <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                    <!-- Inputs -->
                    <div class="space-y-6">
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">利用したいサービス</label>
                            <select id="sim-service-type" class="w-full p-3 border border-gray-300 rounded-lg focus:ring-[#84A98C] focus:border-[#84A98C]">
                                <option value="public_nagoya">行政：認可保育園（名古屋/日額）</option>
                                <option value="public_hourly">行政：一時預かり（時間制）</option>
                                <option value="private_sitter">民間：ベビーシッター</option>
                                <option value="private_room">民間：託児所</option>
                            </select>
                        </div>

                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">預ける時間（時間）</label>
                            <input type="range" id="sim-hours" min="1" max="8" value="3" class="w-full h-2 bg-gray-200 rounded-lg appearance-none cursor-pointer">
                            <div class="flex justify-between text-xs text-gray-500 mt-1">
                                <span>1h</span><span>4h</span><span>8h</span>
                            </div>
                            <div class="text-right font-bold text-[#84A98C] mt-1"><span id="sim-hours-val">3</span> 時間</div>
                        </div>

                        <div class="space-y-2">
                            <label class="flex items-center space-x-3">
                                <input type="checkbox" id="sim-reg-fee" class="form-checkbox h-5 w-5 text-[#84A98C]">
                                <span class="text-gray-700">初回登録料 / 入会金が必要</span>
                            </label>
                            <label class="flex items-center space-x-3">
                                <input type="checkbox" id="sim-meal" class="form-checkbox h-5 w-5 text-[#84A98C]">
                                <span class="text-gray-700">給食・おやつを依頼する</span>
                            </label>
                             <label class="flex items-center space-x-3">
                                <input type="checkbox" id="sim-transport" class="form-checkbox h-5 w-5 text-[#84A98C]">
                                <span class="text-gray-700">送迎代 / 交通費がかかる</span>
                            </label>
                        </div>
                    </div>

                    <!-- Results -->
                    <div class="flex flex-col justify-center items-center bg-[#FAFAF9] rounded-xl p-6 border-2 border-dashed border-gray-200">
                        <h4 class="text-gray-500 font-medium mb-2">予想合計金額</h4>
                        <div class="text-4xl font-bold text-gray-800 mb-2">¥<span id="sim-total">0</span></div>
                        <div class="text-sm text-gray-500 mb-6">内訳: 基本料 ¥<span id="sim-base">0</span> + 追加費用 ¥<span id="sim-extra">0</span></div>
                        
                        <div id="sim-advice" class="text-sm bg-white p-4 rounded-lg shadow-sm border border-gray-100 w-full text-center text-gray-600">
                            <!-- Advice text injected here -->
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Section 3: Strategies & Tips -->
    <section class="max-w-6xl mx-auto px-4 py-12">
        <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <!-- Strategy 1 -->
            <div class="bg-white p-6 rounded-xl shadow-md border-l-4 border-[#F2CC8F]">
                <h4 class="text-xl font-bold mb-3 flex items-center">
                    <span class="text-2xl mr-2">💡</span> 賢く安く抑える3つの極意
                </h4>
                <ul class="space-y-3 text-gray-600">
                    <li class="flex items-start">
                        <span class="text-[#F2CC8F] font-bold mr-2">1.</span>
                        <span><strong>自治体の「助成金」を指名買い：</strong> シッター利用でも、自治体の補助（例：1時間2500円補助）を使えば実質数百円になるケースがあります。</span>
                    </li>
                    <li class="flex items-start">
                        <span class="text-[#F2CC8F] font-bold mr-2">2.</span>
                        <span><strong>「パック料金」を狙う：</strong> 3時間以上なら「半日パック」がお得な施設が多いです。カラオケ＋掃除ならパックが最適！</span>
                    </li>
                    <li class="flex items-start">
                        <span class="text-[#F2CC8F] font-bold mr-2">3.</span>
                        <span><strong>福利厚生を掘り起こす：</strong> 会社の福利厚生（ベネフィット・ワンなど）の割引券、育休中でも使えるか確認しましたか？</span>
                    </li>
                </ul>
            </div>

            <!-- Strategy 2 -->
            <div class="bg-white p-6 rounded-xl shadow-md border-l-4 border-[#84A98C]">
                <h4 class="text-xl font-bold mb-3 flex items-center">
                    <span class="text-2xl mr-2">🛡</span> 追加費用の落とし穴対策
                </h4>
                <ul class="space-y-3 text-gray-600">
                    <li class="flex items-start">
                        <span class="text-[#84A98C] font-bold mr-2">✔</span>
                        <span><strong>食事代：</strong> 公立は実費（200-300円）ですが、民間でお弁当発注だと1000円近くかかることも。「持参」で節約！</span>
                    </li>
                    <li class="flex items-start">
                        <span class="text-[#84A98C] font-bold mr-2">✔</span>
                        <span><strong>キャンセル料：</strong> 行政は厳しい（1分でも過ぎたら延長料金）。民間は前日キャンセル50%など規定が様々。必ずチェック。</span>
                    </li>
                    <li class="flex items-start">
                        <span class="text-[#84A98C] font-bold mr-2">✔</span>
                        <span><strong>登録料：</strong> 初回のみ数千円かかることが多いです。「初回無料キャンペーン」などを探しましょう。</span>
                    </li>
                </ul>
            </div>
        </div>
    </section>

    <!-- Section 4: Action Plan / Research Checklist -->
    <section id="action-plan" class="max-w-6xl mx-auto px-4 py-12 mb-12">
        <h3 class="text-2xl font-bold text-gray-800 mb-6 text-center">📝 リサーチ開始！自分だけの比較表を作ろう</h3>
        <p class="text-center text-gray-600 mb-8 max-w-2xl mx-auto">
            まずは地域の公式サイトを検索。「一時預かり」「リフレッシュ保育」などのキーワードで見つけたら、この表を埋めてみてください。
        </p>

        <div class="overflow-x-auto bg-white rounded-lg shadow-lg border border-gray-200">
            <table class="min-w-full divide-y divide-gray-200 text-sm md:text-base">
                <thead class="bg-[#84A98C] text-white">
                    <tr>
                        <th class="px-6 py-4 text-left font-semibold">調査項目</th>
                        <th class="px-6 py-4 text-left font-semibold bg-[#6b8c73]">候補 A (行政など)</th>
                        <th class="px-6 py-4 text-left font-semibold bg-[#6b8c73]">候補 B (民間など)</th>
                        <th class="px-6 py-4 text-left font-semibold bg-[#6b8c73]">候補 C (その他)</th>
                    </tr>
                </thead>
                <tbody class="divide-y divide-gray-100 text-gray-700">
                    <tr class="bg-gray-50">
                        <td class="px-6 py-3 font-medium text-gray-900">施設・サービス名</td>
                        <td class="px-6 py-3" contenteditable="true" style="background-color: #fffff0;">(例) 〇〇保育園</td>
                        <td class="px-6 py-3" contenteditable="true" style="background-color: #fffff0;">(例) キッズライン</td>
                        <td class="px-6 py-3" contenteditable="true" style="background-color: #fffff0;"></td>
                    </tr>
                    <tr>
                        <td class="px-6 py-3 font-medium text-gray-900">基本料金 (1時間あたり)</td>
                        <td class="px-6 py-3" contenteditable="true"></td>
                        <td class="px-6 py-3" contenteditable="true"></td>
                        <td class="px-6 py-3" contenteditable="true"></td>
                    </tr>
                    <tr class="bg-gray-50">
                        <td class="px-6 py-3 font-medium text-gray-900">パック料金 / 日額</td>
                        <td class="px-6 py-3" contenteditable="true"></td>
                        <td class="px-6 py-3" contenteditable="true"></td>
                        <td class="px-6 py-3" contenteditable="true"></td>
                    </tr>
                    <tr>
                        <td class="px-6 py-3 font-medium text-gray-900">初期費用 (登録料など)</td>
                        <td class="px-6 py-3" contenteditable="true"></td>
                        <td class="px-6 py-3" contenteditable="true"></td>
                        <td class="px-6 py-3" contenteditable="true"></td>
                    </tr>
                    <tr class="bg-gray-50">
                        <td class="px-6 py-3 font-medium text-gray-900">食事代 / おやつ代</td>
                        <td class="px-6 py-3" contenteditable="true"></td>
                        <td class="px-6 py-3" contenteditable="true"></td>
                        <td class="px-6 py-3" contenteditable="true"></td>
                    </tr>
                    <tr>
                        <td class="px-6 py-3 font-medium text-gray-900">予約方法 / 期限</td>
                        <td class="px-6 py-3" contenteditable="true" class="text-xs text-gray-500">(例) 電話のみ/1週間前</td>
                        <td class="px-6 py-3" contenteditable="true" class="text-xs text-gray-500">(例) アプリ/前日OK</td>
                        <td class="px-6 py-3" contenteditable="true"></td>
                    </tr>
                    <tr class="bg-gray-50">
                        <td class="px-6 py-3 font-medium text-gray-900">場所 / 送迎</td>
                        <td class="px-6 py-3" contenteditable="true"></td>
                        <td class="px-6 py-3" contenteditable="true"></td>
                        <td class="px-6 py-3" contenteditable="true"></td>
                    </tr>
                    <tr>
                        <td class="px-6 py-3 font-medium text-gray-900">備考 (助成金など)</td>
                        <td class="px-6 py-3" contenteditable="true"></td>
                        <td class="px-6 py-3" contenteditable="true"></td>
                        <td class="px-6 py-3" contenteditable="true"></td>
                    </tr>
                </tbody>
            </table>
        </div>
        <p class="text-right text-xs text-gray-400 mt-2">* この表はブラウザ上で直接入力できます（保存はされません）</p>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-800 text-white py-8">
        <div class="max-w-6xl mx-auto px-4 text-center">
            <p class="mb-2">Mom's Me-Time Strategy Center</p>
            <p class="text-sm text-gray-400">
                1人の時間は、家族を放り出すことではありません。<br>
                笑顔で「おかえり」と言うための、大切なエネルギーチャージです。
            </p>
        </div>
    </footer>

    <!-- JavaScript Logic -->
    <script>
        // State Management
        const state = {
            mode: 'general', // 'general' or 'nagoya'
            chartInstance: null
        };

        // Data Store
        const dataStore = {
            general: {
                label: "全国平均",
                hourlyRates: {
                    public: 800, // Avg administrative hourly
                    private: 1800, // Avg private/daycare
                    sitter: 3000   // Avg sitter
                },
                descriptions: [
                    {
                        title: "行政：一時預かり",
                        price: "1時間 500〜1,000円",
                        pros: "とにかく安い。保育士常駐で安心。",
                        cons: "予約が激戦。利用理由を聞かれる場合あり。",
                        color: "bg-blue-50 border-blue-200"
                    },
                    {
                        title: "民間：ベビーシッター",
                        price: "1時間 2,500〜4,000円",
                        pros: "自宅に来てくれる。予約が取りやすい。送迎も可。",
                        cons: "料金が高い。相性の良し悪しがある。",
                        color: "bg-orange-50 border-orange-200"
                    }
                ]
            },
            nagoya: {
                label: "名古屋市",
                hourlyRates: {
                    public: 150, // Calculated: 1200 yen / 8 hours approx for graph visualization purpose or flat rate logic handled in chart update
                    private: 1200, // Private daycare avg
                    sitter: 3000   // Sitter avg
                },
                // Specifically for chart logic: Nagoya Public is flat 1200 yen/day. 
                // We will handle this custom logic in the chart update function.
                descriptions: [
                    {
                        title: "行政：一時保育（日額制）",
                        price: "1日 1,200円 (0-2歳)",
                        pros: "圧倒的コスパ！8時間預けてもこの価格。給食あり(+200円)。",
                        cons: "リフレッシュ利用は月3日まで。面談・予約必須。",
                        color: "bg-[#84A98C] bg-opacity-10 border-[#84A98C]"
                    },
                    {
                        title: "短時間一時預かり (758キッズ等)",
                        price: "1時間 800円",
                        pros: "1時間単位で使いやすい。買い物や美容院に最適。",
                        cons: "最大3時間などの制限あり。",
                        color: "bg-blue-50 border-blue-200"
                    }
                ]
            }
        };

        // DOM Elements
        const btnGeneral = document.getElementById('btn-general');
        const btnNagoya = document.getElementById('btn-nagoya');
        const serviceDetails = document.getElementById('service-details');
        const chartCtx = document.getElementById('costChart').getContext('2d');

        // Chart Initialization
        function initChart() {
            state.chartInstance = new Chart(chartCtx, {
                type: 'bar',
                data: {
                    labels: ['1時間利用', '3時間利用', '6時間利用'],
                    datasets: []
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: { position: 'bottom' },
                        tooltip: {
                            callbacks: {
                                label: function(context) {
                                    return context.dataset.label + ': ' + context.raw.toLocaleString() + '円';
                                }
                            }
                        }
                    },
                    scales: {
                        y: {
                            beginAtZero: true,
                            title: { display: true, text: '料金 (円)' }
                        }
                    }
                }
            });
            updateView();
        }

        // Update View (Chart & Cards) based on mode
        function updateView() {
            // Style Buttons
            if (state.mode === 'general') {
                btnGeneral.className = "px-6 py-2 rounded-full bg-gray-800 text-white font-medium shadow-md transition";
                btnNagoya.className = "px-6 py-2 rounded-full bg-white border border-gray-300 text-gray-600 font-medium transition hover:bg-gray-50";
            } else {
                btnGeneral.className = "px-6 py-2 rounded-full bg-white border border-gray-300 text-gray-600 font-medium transition hover:bg-gray-50";
                btnNagoya.className = "px-6 py-2 rounded-full bg-[#84A98C] text-white font-medium shadow-md transition";
            }

            // Update Cards
            const info = dataStore[state.mode];
            serviceDetails.innerHTML = info.descriptions.map(item => `
                <div class="${item.color} border p-4 rounded-xl shadow-sm">
                    <h5 class="font-bold text-lg text-gray-800 flex justify-between">
                        ${item.title}
                        <span class="text-sm bg-white px-2 py-1 rounded border border-gray-200">${item.price}</span>
                    </h5>
                    <div class="mt-3 text-sm grid grid-cols-2 gap-2">
                        <div>
                            <span class="font-bold text-[#84A98C]">メリット:</span>
                            <p class="text-gray-600">${item.pros}</p>
                        </div>
                        <div>
                            <span class="font-bold text-red-400">注意点:</span>
                            <p class="text-gray-600">${item.cons}</p>
                        </div>
                    </div>
                </div>
            `).join('');

            // Update Chart Data
            const hours = [1, 3, 6];
            let datasets = [];

            if (state.mode === 'general') {
                datasets = [
                    {
                        label: '行政 (一時預かり)',
                        data: hours.map(h => h * 800),
                        backgroundColor: '#93C5FD',
                        borderRadius: 4
                    },
                    {
                        label: '民間 (シッター)',
                        data: hours.map(h => h * 3000),
                        backgroundColor: '#FCA5A5',
                        borderRadius: 4
                    }
                ];
            } else {
                // Nagoya Logic: Public is flat 1200 yen (approx, assuming 0-2yo) + 200 meal
                // Note: Nagoya public is typically per day, so 1h, 3h, 6h costs are roughly the same (1200 yen base)
                datasets = [
                    {
                        label: '名古屋 行政 (日額制)',
                        data: [1200, 1200, 1400], // Assuming +200 meal for longer stay
                        backgroundColor: '#84A98C',
                        borderRadius: 4
                    },
                    {
                        label: '短時間預かり (時間制)',
                        data: hours.map(h => h * 800),
                        backgroundColor: '#93C5FD',
                        borderRadius: 4
                    },
                    {
                        label: '民間シッター',
                        data: hours.map(h => h * 3000),
                        backgroundColor: '#FCA5A5',
                        borderRadius: 4
                    }
                ];
            }

            state.chartInstance.data.datasets = datasets;
            state.chartInstance.update();
        }

        // Event Listeners for Mode Switch
        btnGeneral.addEventListener('click', () => { state.mode = 'general'; updateView(); });
        btnNagoya.addEventListener('click', () => { state.mode = 'nagoya'; updateView(); });

        // --- Simulator Logic ---
        const simService = document.getElementById('sim-service-type');
        const simHours = document.getElementById('sim-hours');
        const simHoursVal = document.getElementById('sim-hours-val');
        const simReg = document.getElementById('sim-reg-fee');
        const simMeal = document.getElementById('sim-meal');
        const simTransport = document.getElementById('sim-transport');

        const simTotal = document.getElementById('sim-total');
        const simBase = document.getElementById('sim-base');
        const simExtra = document.getElementById('sim-extra');
        const simAdvice = document.getElementById('sim-advice');

        function calculateSim() {
            const h = parseInt(simHours.value);
            simHoursVal.textContent = h;

            let baseRate = 0;
            let totalBase = 0;
            let extras = 0;
            let advice = "";

            const type = simService.value;

            if (type === 'public_nagoya') {
                // Nagoya Public: 1200 yen flat (0-2yo assumption)
                totalBase = 1200; 
                advice = "名古屋の行政一時保育は時間に関わらず日額固定がお得！(3歳以上は800円)";
                if (simMeal.checked) {
                    extras += 200; // Nagoya specific meal cost
                }
            } else if (type === 'public_hourly') {
                baseRate = 800;
                totalBase = baseRate * h;
                advice = "短時間の利用なら手軽ですが、長時間だと日額制の方が安くなるかも。";
                if (simMeal.checked) extras += 300; // Generic meal
            } else if (type === 'private_sitter') {
                baseRate = 3000;
                totalBase = baseRate * h;
                advice = "基本料は高いですが、送迎や自宅保育のメリット大。自治体助成があれば激変します！";
                if (simTransport.checked) extras += 1000; // Avg transport
            } else if (type === 'private_room') {
                baseRate = 1500;
                totalBase = baseRate * h;
                advice = "商業施設内などの託児所。入会金がかかるケースが多いです。";
                if (simMeal.checked) extras += 800; // Bento/Meal
            }

            // Registration Fee
            if (simReg.checked) {
                if (type.includes('public')) extras += 0; // Usually free/low
                else extras += 5000; // Avg private reg fee
            }

            const total = totalBase + extras;

            // Formatting
            simTotal.textContent = total.toLocaleString();
            simBase.textContent = totalBase.toLocaleString();
            simExtra.textContent = extras.toLocaleString();
            simAdvice.textContent = advice;
        }

        // Attach Sim Listeners
        [simService, simHours, simReg, simMeal, simTransport].forEach(el => {
            el.addEventListener('input', calculateSim);
            el.addEventListener('change', calculateSim);
        });

        // Smooth Scroll
        window.scrollToSection = (id) => {
            document.getElementById(id).scrollIntoView({ behavior: 'smooth' });
        };

        // Initialize
        initChart();
        calculateSim();

    </script>
</body>
</html>
