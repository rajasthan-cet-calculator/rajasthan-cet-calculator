# Rajasthan CET Marks Calculator

## चलाने का तरीका
1. ZIP extract करें।
2. `index.html` को Chrome में खोलें। किसी server की जरूरत नहीं।
3. Admin Panel में default password `CETadmin@2026` है।
4. Shift और Series चुनकर 120 प्रश्नों की Answer Key भरें और सेव करें।
5. विद्यार्थी अपनी Shift/Series चुनकर OMR के उत्तर भरें और Marks देखें।

## निःशुल्क Hosting
GitHub Pages:
1. GitHub पर नया Public repository बनाएं।
2. `index.html` upload करें।
3. Settings → Pages → Deploy from a branch → `main` और `/root` चुनें।
4. Save के बाद मिलने वाले URL पर वेबसाइट खुलेगी।

## महत्वपूर्ण सीमाएँ
- यह शुरुआती single-file demo है। Answer Key और Admin password उसी ब्राउज़र के localStorage में सेव होते हैं।
- यह वास्तविक सुरक्षित Admin login नहीं है; साइट का source देखने वाला व्यक्ति client-side password/key तक पहुँच सकता है।
- अलग-अलग डिवाइसों पर Answer Key साझा नहीं होगी। वास्तविक सार्वजनिक उपयोग के लिए Firebase Authentication + Firestore (security rules सहित) या अन्य backend जोड़ना होगा।
- इस demo में marking rule: सही +2, गलत −1/3, खाली −1/3, E भरा 0 लागू है। इसे आधिकारिक अधिसूचना/answer key के अनुसार सत्यापित करें।
- विद्यार्थियों के नाम/मोबाइल नंबर सर्वर पर नहीं भेजे जाते; मोबाइल नंबर वैकल्पिक है और इस संस्करण में इस्तेमाल नहीं होता।
