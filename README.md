<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ज्ञान • जीवन के महत्वपूर्ण सलाह</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
    
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+Devanagari:wght@400;500;700&display=swap');
        
        body {
            font-family: 'Noto Sans Devanagari', system-ui, sans-serif;
        }
        
        .point-card {
            animation: fadeInUp 0.6s ease forwards;
            opacity: 0;
        }
        
        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(40px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .number-circle {
            background: linear-gradient(135deg, #4f46e5, #7c3aed);
            transition: all 0.4s ease;
        }
        
        .point-card:hover .number-circle {
            transform: scale(1.15) rotate(8deg);
        }
        
        .header-bg {
            background: linear-gradient(135deg, #1e2937, #312e81);
        }
    </style>
</head>
<body class="bg-gradient-to-br from-zinc-100 via-indigo-50 to-slate-100 dark:from-zinc-950 dark:via-slate-900 dark:to-zinc-950 min-h-screen">

    <div id="progressBar" class="fixed top-0 left-0 h-1 bg-gradient-to-r from-indigo-500 to-purple-600 z-50 transition-all"></div>

    <div class="max-w-3xl mx-auto px-4 py-10">

        <!-- Header -->
        <div class="header-bg text-white rounded-3xl p-12 mb-12 text-center shadow-2xl relative overflow-hidden">
            <i class="fa-solid fa-lightbulb text-7xl mb-6 text-yellow-300"></i>
            <h1 class="text-5xl md:text-6xl font-bold">ज्ञान</h1>
            <p class="text-2xl mt-3 opacity-90">जीवन के महत्वपूर्ण ज्ञान और सलाह</p>
        </div>

        <!-- Search -->
        <div class="mb-10">
            <input type="text" id="searchInput" 
                   class="w-full px-6 py-5 rounded-3xl text-lg shadow-inner focus:outline-none focus:border-indigo-400 bg-white dark:bg-slate-800"
                   placeholder="🔍 खोजें...">
        </div>

        <!-- Points -->
        <div id="pointsContainer" class="space-y-8"></div>

        <div class="text-center mt-20 mb-10">
            <p class="inline-flex items-center gap-3 bg-white dark:bg-slate-800 px-8 py-4 rounded-2xl shadow text-slate-600 dark:text-slate-400">
                ❤️ पढ़ो • सोचो • लागू करो • बदल जाओ
            </p>
        </div>
    </div>

    <!-- Back to Top -->
    <button id="backToTop" class="fixed bottom-8 right-8 w-14 h-14 bg-indigo-600 hover:bg-indigo-700 text-white rounded-2xl shadow-xl flex items-center justify-center text-2xl transition-all hidden">
        ↑
    </button>

    <script>
        const pointsData = [
            {num: 1, text: "अगर आपको जो फसल काट रहे हो वो पसंद नहीं है, तो पहले उस बीज की जाँच करो जो तुम बो रहे हो।"},
            {num: 2, text: "पढ़ने का असली लक्ष्य याद करना नहीं, बल्कि उस ज्ञान को अपने जीवन में लागू करना है। जानकारी को सिर्फ रटने में समय बर्बाद मत करो, उसे इस्तेमाल करो।"},
            {num: 3, text: "जितना ज्यादा धन, रूप या सफलता तुम्हारे पास होगी, उतना कम आकर्षक व्यवहार करने की जरूरत पड़ेगी। जितना कम होगा, उतना ज्यादा अच्छा व्यवहार दिखाना पड़ेगा।"},
            {num: 4, text: "किसी भी समूह का हिस्सा मत बनो। किसी भी लड़ाई में किसी का पक्ष मत लो। भीड़ से अलग दिखने की कोशिश मत करो — बस भीड़ से दूर रहो और अनदेखा करो।"},
            {num: 5, text: "सोशल मीडिया और ज़माने की अस्थायी भावनाओं (trends) से दूर रहो। उनकी मूर्खता तुम्हें भी संक्रमित कर देगी।"},
            {num: 6, text: "किसी भी धर्म, दर्शन या राजनीतिक विचारधारा से पूरी तरह सहमत मत हो जाओ। लेबल रहित और बंधन-मुक्त रहो।"},
            {num: 7, text: "वासना (lust) अंतिम और सबसे कठिन बॉस है। इसे जीत लो। फिर देखना, पूरी दुनिया तुम्हारी इच्छा के आगे झुक जाएगी।"},
            {num: 8, text: "छोटी-छोटी प्रतिकूल परिस्थितियों में तुम कैसे व्यवहार करते हो, यह तुम्हारे असली चरित्र को उजागर कर देता है।"},
            {num: 9, text: "जब छात्र सचमुच तैयार हो जाता है, तो शिक्षक प्रकट होता है। और जब वह पूरी तरह तैयार हो जाता है, तो शिक्षक गायब हो जाता है।"},
            {num: 10, text: "कला, मशीन, घर या रिश्ता — जो भी तुम बनाते हो, वह तुम्हारी अंदरूनी इच्छाओं का प्रतिबिंब होता है।"},
            {num: 11, text: "रखरखाव हमेशा मरम्मत से सस्ता होता है।"},
            {num: 12, text: "किताबें पढ़ना मानसिक जिम जाना जैसा है। यह तुम्हारी ध्यान अवधि और गहन काम करने की क्षमता बढ़ाता है।"},
            {num: 13, text: "तुम्हें ज्यादा समय की जरूरत नहीं है, तुम्हें कम distractions (विकर्षणों) की जरूरत है।"},
            {num: 14, text: "हर कदम पर दो विकल्प आते हैं: समय बचाने के लिए पैसा खर्च करो या पैसे बचाने के लिए समय खर्च करो। सफल लोग पहले विकल्प को चुनते हैं।"},
            {num: 15, text: "प्रचार से पहली बिक्री हो सकती है, लेकिन बाकी सारी बिक्री के लिए विश्वास (trust) बनाना जरूरी है।"},
            {num: 16, text: "पछतावा प्रगति का संकेत है। अगर अपने अतीत को देखकर तुम खुद को मूर्ख लगते हो, तो बधाई हो — तुम बड़े हो गए हो।"},
            {num: 17, text: "सुंदरता पुरुषों को आकर्षित करती है, इसलिए लड़कियाँ सौंदर्य प्रसाधन इस्तेमाल करती हैं। शक्ति महिलाओं को आकर्षित करती है, इसलिए पुरुष साम्राज्य बनाते हैं।"},
            {num: 18, text: "जो व्यक्ति गुस्से में घर छोड़कर जाता है, वह वापस आ सकता है। लेकिन जो मुस्कुराते हुए शांतिपूर्वक चला जाता है, वह आमतौर पर कभी वापस नहीं आता।"},
            {num: 19, text: "दवा लेने की बजाय कभी-कभी एक दिन का उपवास करो। तुम्हारा शरीर खुद को ठीक करने की अद्भुत क्षमता रखता है।"},
            {num: 20, text: "बहुत ज्यादा जानकारी इकट्ठा करने से तुम्हारी कार्रवाई करने की क्षमता कम हो जाती है।"},
            {num: 21, text: "अगर तुम सौ लोगों की मदद करोगे, तो उनमें से कम से कम 3 हमेशा तुम्हारे लिए अपनी जान की बाजी लगा देंगे।"},
            {num: 22, text: "जिस व्यक्ति के पास वो चीज है जो तुम चाहते हो, उसका अनुसरण करो — वो जो करता है, वही करो।"},
            {num: 23, text: "कम प्रतिक्रिया करना सीखो। जब तुम अपनी प्रतिक्रिया पर नियंत्रण रखते हो, तो कोई भी तुम्हारे साथ छेड़छाड़ नहीं कर सकता।"},
            {num: 24, text: "जब तुम्हारा बेटा पैदा हो, उसके लिए एक ईमेल अकाउंट बना लो। हर उपलब्धि, फोटो और यादें उसमें भेजते रहो।"},
            {num: 25, text: "सुधार की गुंजाइश हमेशा रहती है — चाहे तुम कितने भी साल से किसी काम में हो।"},
            {num: 26, text: "रोकथाम (prevention) बेचना बहुत मुश्किल है। इलाज (cure) बेचना बहुत आसान है।"},
            {num: 27, text: "जो व्यक्ति सुंदरता देखने की क्षमता रखता है, वह कभी बूढ़ा नहीं होता।"},
            {num: 28, text: "अपनी बुद्धिमत्ता मूर्ख लोगों से छिपाकर रखो।"},
            {num: 29, text: "जितना लंबा स्पष्टीकरण, उतना बड़ा झूठ।"},
            {num: 30, text: "प्रकृति में जहरीले जीव अक्सर चमकीले रंग दिखाकर अपनी विषाक्तता की चेतावनी देते हैं।"},
            {num: 31, text: "अपना काम करके रहना भी एक बड़ा talent है।"},
            {num: 32, text: "हमेशा अपने साथ रूमाल रखो। भारत में यह बेहद उपयोगी बहुउद्देशीय चीज है।"},
            {num: 33, text: "आश्रित महिला एक व्यक्ति पर निर्भर होती है। स्वतंत्र महिला कई लोगों पर निर्भर होती है।"},
            {num: 34, text: "किसी व्यक्ति का असली मूल्य इस बात से मापा जाता है कि कितने लोग उस पर भरोसा करते हैं।"},
            {num: 35, text: "अपनी माँ, बहन और पत्नी के अलावा किसी अन्य महिला को कभी पैसा उधार मत दो।"},
            {num: 36, text: "सस्ता डोपामाइन (porn, unnecessary scrolling आदि) सभी दुख और अवसाद का मुख्य कारण है।"},
            {num: 37, text: "आदतें बनाते समय विषय-वस्तु से ज्यादा निरंतरता पर ध्यान दो।"},
            {num: 38, text: "वीर्य तुम्हारे शरीर की सबसे शक्तिशाली ऊर्जा है। इसे बिना वजह बर्बाद मत करो।"},
            {num: 39, text: "घर हमेशा साफ रखने का सबसे अच्छा तरीका: हर चीज को इस्तेमाल के बाद उसके मूल स्थान पर वापस रख दो।"},
            {num: 40, text: "बोलने में बेहतर बनने के लिए अपनी रिकॉर्डिंग सुनो/देखो।"},
            {num: 41, text: "एक रोमांचक जीवन “उबाऊ” लेकिन अनुशासित काम करने से आता है।"},
            {num: 42, text: "पैसा और शराब किसी का असली चरित्र जल्दी उजागर कर देते हैं।"},
            {num: 43, text: "जिस तरह से तुम एक काम करते हो, उसी तरह तुम बाकी सारे काम भी करते हो।"},
            {num: 44, text: "एक निश्चित उम्र के बाद सच्चे पुरुष सेक्स की चर्चा कम करते हैं और व्यापार, निवेश पर बात करते हैं।"},
            {num: 45, text: "सेक्सी होना एक ऊर्जा है, शरीर का प्रकार नहीं।"},
            {num: 46, text: "भूख आत्म-अनुशासन का पहला और सबसे महत्वपूर्ण तत्व है।"},
            {num: 47, text: "वास्तविक सुंदरता विनम्र होती है। वास्तविक धन मौन होता है।"},
            {num: 48, text: "धीमी सफलता चरित्र बनाती है। तेज सफलता अहंकार बनाती है।"},
            {num: 49, text: "महिलाओं को अपने जीवन का पूरक बनाओ, केंद्र मत बनाओ।"},
            {num: 50, text: "किसी व्यक्ति के चरित्र की सबसे सच्ची परीक्षा तब होती है जब कोई उसे देख नहीं रहा होता।"},
            {num: 51, text: "भले ही तुम किसी पर भरोसा करते हो, फिर भी सब कुछ मत बताओ। गोपनीयता शक्ति है।"},
            {num: 52, text: "अगर तुम बिना युद्ध के किसी राष्ट्र को कमजोर करना चाहते हो, तो युवा पीढ़ी में नग्नता और अश्लीलता को सामान्य बना दो।"},
            {num: 53, text: "शीघ्र सफलता चाहते हो? तो शीघ्र असफल होने की हिम्मत करो।"},
            {num: 54, text: "कभी खुद पर काम करना बंद मत करो।"},
            {num: 55, text: "सर्वोत्तम व्यवसाय: तुम खुद। अपना व्यक्तिगत ब्रांड बनाओ।"},
            {num: 56, text: "निजी तौर पर आलोचना करो, सार्वजनिक रूप से प्रशंसा करो।"},
            {num: 57, text: "जब भी तुम किसी चीज को बहुत ज्यादा नकारोगे, वही चीज तुम्हारी जेल बन जाएगी।"},
            {num: 58, text: "भूखे पेट कभी किराने की शॉपिंग मत करो।"},
            {num: 59, text: "कभी-कभी सिर्फ 20 सेकंड का अदम्य साहस दूसरों की मदद करने के लिए काफी होता है।"},
            {num: 60, text: "इमानदार व्यक्ति को धोखा देना कठिन है।"},
            {num: 61, text: "आप जितना अधिक खरीद करते हैं उतना ही फसते जाते हैं।"},
            {num: 62, text: "अमीर बनने के लिए बहुत सारे तरीके हैं, लेकिन गरीब बनने के लिए सिर्फ एक ही तरीका है — कुछ न करें।"},
            {num: 63, text: "लोग पेड़ काटकर किताब बनाते हैं और उसी किताब में लिख देते हैं कि “पेड़ नहीं काटने चाहिए”।"},
            {num: 64, text: "पैसा एक साधन है, लक्ष्य नहीं। लक्ष्य तो स्वतंत्रता है।"},
            {num: 65, text: "खुद से वादा करो कि तुम हमेशा वही जीवन जियोगे जो तुम सचमुच जीना चाहते हो।"},
            {num: 66, text: "खुद से वादा करो कि अब कम तनाव लोगे और ज्यादा मुस्कुराओगे।"},
            {num: 67, text: "इंटरनेट फ्री नहीं है, हम फ्री हैं।"},
            {num: 68, text: "अपने भोजन को औषधि की तरह खाओ, वरना एक दिन दवा को भोजन की तरह खाना पड़ेगा।"},
            {num: 69, text: "किसी संस्कृति को नष्ट करने के लिए किताबें जलाना जरूरी नहीं है। बस लोगों को उन्हें पढ़ना बंद करवा दो।"},
            {num: 70, text: "इस बात का ध्यान रखो कि तुम किस चीज पर ध्यान दे रहे हो, क्योंकि जिस चीज पर ध्यान देते हो, उसका महत्व समय के साथ बढ़ता जाता है।"},
            {num: 71, text: "ध्यान ही भक्ति का आरंभ है।"},
            {num: 72, text: "अगर कोई पिता अपने बच्चों को नहलाता है तो दोनों हंसते हैं। और अगर कोई बेटा अपने पिता को नहलाता है तो दोनों रोते हैं।"},
            {num: 73, text: "जिसने तुम्हें अपनी कोख में पाला था, उसकी देखभाल करने के लिए एक अलग तरह की ताकत चाहिए होती है।"},
            {num: 74, text: "एक बार जब तुम अपनी वासना को नियंत्रित करना सीख जाते हो, तब शहर में दिखने वाली खूबसूरत महिलाएं तुम्हारी आत्मा के लिए वायरलेस चार्जर की तरह काम करती हैं।"},
            {num: 75, text: "हर दिन सोने से पहले जागने की तुलना में थोड़ा ज्यादा समझदार बनकर सोना चाहिए।"},
            {num: 76, text: "किताबें पढ़ो — ब्लॉग नहीं, समाचार नहीं, यूट्यूब वीडियो नहीं।"},
            {num: 77, text: "क्रिया से सूचना उत्पन्न होती है। अगर समझ नहीं आ रहा कि क्या करना है, तो कुछ भी कर दो।"},
            {num: 78, text: "तेज गति से पढ़ना धोखा है। जितनी तेजी से पढ़ोगे, उतना कम समझ पाओगे।"},
            {num: 79, text: "दूसरों के लिए भोजन बनाना उच्च कोटि का कार्य है।"},
            {num: 80, text: "जब भी बाहर जाओ तो हमेशा कुछ नकदी साथ रखो।"},
            {num: 81, text: "कोई न कोई अभी भी तुम्हारे वर्तमान जीवन के लिए प्रार्थना कर रहा है।"},
            {num: 82, text: "अगर किसी अजनबी से अपने फोन से फोटो खिंचवानी हो तो पहले फोन को लॉक कर लो।"},
            {num: 83, text: "दूसरों के कामों और व्यवहार में अनावश्यक रूप से मत उलझो।"},
            {num: 84, text: "जितना हो सके मौन रहो, क्योंकि इंसान की जुबान ही सबसे ज्यादा गलतियाँ करवाती है।"},
            {num: 85, text: "भावनाओं में बहने के बजाय बुद्धि का सहारा लो।"},
            {num: 86, text: "अगर भविष्य साफ नहीं दिख रहा हो, तो वर्तमान को बेहतर बनाने पर ध्यान दो।"},
            {num: 87, text: "सच्ची महानता वह है, जब इंसान ताकत में होकर भी क्षमा कर दे।"},
            {num: 88, text: "समय की कदर करो, क्योंकि सही समय पर किया गया काम ही सही फल देता है।"},
            {num: 89, text: "मोह ही दुखों का मुख्य कारण है।"},
            {num: 90, text: "अत्यधिक खुशी या गहरे दुख में कोई बड़ा फैसला मत लो।"},
            {num: 91, text: "कर्म का नियम सब पर समान है — जो तुम करोगे, वही एक न एक दिन लौटकर आएगा।"},
            {num: 92, text: "यह शरीर नश्वर है, इसलिए ध्यान अपने कर्मों पर दो।"},
            {num: 93, text: "दुनिया में सिर्फ तीन तरह की करेंसी चलती हैं: समय • पैसा • ज्ञान।"},
            {num: 94, text: "“समझदार समझता है, समझाता नहीं।”"}
        ];

        function renderPoints(points) {
            const container = document.getElementById('pointsContainer');
            container.innerHTML = '';

            points.forEach((point, index) => {
                const card = document.createElement('div');
                card.className = `point-card bg-white dark:bg-slate-800 rounded-3xl shadow-xl p-8 border border-slate-100 dark:border-slate-700`;
                card.style.animationDelay = `${index * 80}ms`;
                
                card.innerHTML = `
                    <div class="flex gap-6">
                        <div class="number-circle w-14 h-14 flex-shrink-0 rounded-2xl flex items-center justify-center text-white font-bold text-3xl shadow-lg">
                            ${point.num}
                        </div>
                        <div class="flex-1 pt-1">
                            <p class="text-[1.1rem] leading-relaxed text-slate-700 dark:text-slate-300">${point.text}</p>
                            <button onclick="copyToClipboard(${point.num})" 
                                    class="mt-5 flex items-center gap-2 text-indigo-600 dark:text-indigo-400 hover:text-indigo-700 text-sm font-medium">
                                <i class="fa-solid fa-copy"></i> कॉपी करें
                            </button>
                        </div>
                    </div>
                `;
                container.appendChild(card);
            });
        }

        window.copyToClipboard = function(num) {
            const point = pointsData.find(p => p.num === num);
            if (point) {
                navigator.clipboard.writeText(point.text).then(() => {
                    alert('✅ पॉइंट कॉपी कर लिया गया!');
                });
            }
        };

        // Search Functionality
        document.getElementById('searchInput').addEventListener('input', (e) => {
            const term = e.target.value.toLowerCase();
            const filtered = pointsData.filter(point => 
                point.text.toLowerCase().includes(term)
            );
            renderPoints(filtered);
        });

        // Dark Mode + Scroll Effects
        const backToTop = document.getElementById('backToTop');
        window.addEventListener('scroll', () => {
            backToTop.classList.toggle('hidden', window.scrollY < 400);
            
            const winScroll = document.body.scrollTop || document.documentElement.scrollTop;
            const height = document.documentElement.scrollHeight - document.documentElement.clientHeight;
            const scrolled = (winScroll / height) * 100;
            document.getElementById("progressBar").style.width = scrolled + "%";
        });

        backToTop.addEventListener('click', () => window.scrollTo({ top: 0, behavior: 'smooth' }));

        // Initial Render
        renderPoints(pointsData);
    </script>
</body>
</html>
