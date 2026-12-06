DHANLAXMI LIBRARY — Version 4

नए फीचर्स:
- विद्यार्थी जोड़ते समय फीस पूरी जमा / आंशिक जमा / बाकी
- बाकी फीस की गणना और अलग-अलग Paid / Partial / Pending filter
- विद्यार्थी फोटो अपलोड (फोटो छोटा करके डिवाइस में सेव)
- विद्यार्थी की सीट बदलें
- फीस जमा और Renewal: पूरा मासिक शुल्क भरने पर ही एक महीने की वैधता आगे बढ़ेगी
- PDF/Print रसीद
- WhatsApp फीस / expiry reminder (मैसेज भेजने से पहले WhatsApp में खुलता है)
- Owner name/mobile, logo dashboard, PIN, local backup/restore
- Cabin A-E, कुल 30 सीट

अपडेट लगाने का तरीका:
1. GitHub repository खोलें।
2. पुरानी छह फाइलें हटाएँ या नई फाइलें उसी नाम से replace/upload करें।
3. इस ZIP की index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, README_HI.txt repository root में रखें।
4. Commit changes करें। GitHub Pages कुछ मिनट में अपडेट होगा।
5. iPhone Home Screen ऐप बंद करके दोबारा खोलें। यदि पुराना cache दिखे तो Safari में साइट खोलकर reload करें; service worker cache v4 है।

डेटा माइग्रेशन:
- App का localStorage key वही रखा गया है ताकि उसी iPhone/Same website origin पर पुराना student data बना रहे।
- पुराने रिकॉर्ड पर paidThisCycle का default 0 रखा जाएगा; पुराने records के payment status को नए schema में manually जाँचना/अपडेट करना उचित है। पुराने payment history entries सुरक्षित रहती हैं।
- अपडेट से पहले Settings से JSON backup डाउनलोड करें।

सुरक्षा/सीमाएँ:
- यह अभी single-device local storage ऐप है। Cloud backup / multi-device sync अभी सक्रिय नहीं है।
- PIN local device lock है, server authentication नहीं।
- फोटो और रिकॉर्ड browser storage में सेव होते हैं; नियमित JSON backup रखें।
- WhatsApp reminder केवल संदेश तैयार करके WhatsApp खोलता है; user को खुद Send दबाना होगा।
- Attendance सिस्टम शामिल नहीं है।
