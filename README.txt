Lily mobile starter
===================

यह Lily का शुरुआती PWA प्रोटोटाइप है:
- मोबाइल फ्रेंडली स्क्रीन
- Chrome Web Speech API से बोलकर इनपुट (यदि ब्राउज़र सपोर्ट करे)
- ब्राउज़र text-to-speech से हिंदी आवाज़
- Home Screen पर जोड़ने योग्य PWA फाइलें

महत्वपूर्ण:
यह अभी वास्तविक generative AI से कनेक्ट नहीं है। अभी demo replies हैं।
सुरक्षित AI जवाबों के लिए HTTPS पर होस्ट किया हुआ backend/API proxy जोड़ना होगा।
API key को index.html या मोबाइल ऐप में कभी न डालें।

मोबाइल पर उपयोग:
1. इस ZIP को extract करें।
2. फाइलों को HTTPS static hosting (जैसे GitHub Pages) पर publish करें।
3. Android Chrome में प्रकाशित HTTPS URL खोलें।
4. Microphone permission दें।
5. Chrome menu > Add to Home screen / Install app चुनें।

नोट: माइक्रोफोन की speech recognition सुविधा Chrome/डिवाइस/भाषा के अनुसार बदल सकती है।
