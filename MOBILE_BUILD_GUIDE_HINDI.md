# Laila 3D — मोबाइल से APK बनाने का तरीका

यह प्रोजेक्ट कंप्यूटर के बिना GitHub की cloud build सुविधा से APK बनाने के लिए तैयार किया गया है।

## फोन से APK बनाने के चरण

1. Chrome में https://github.com खोलें और अपने ईमेल से मुफ्त अकाउंट बनाएं/लॉगिन करें।
2. नया repository बनाएं। नाम `Laila3D` रखें और Public या Private चुनें।
3. इस ZIP को फोन में extract करें। Hidden `.github` फोल्डर भी अपलोड होना चाहिए।
4. GitHub repository में **Add file → Upload files** से extracted project की सभी फाइलें/फोल्डर अपलोड करके Commit करें। मोबाइल वेबसाइट में hidden `.github` फोल्डर अपलोड करना कठिन हो सकता है; जरूरत पड़े तो GitHub का browser desktop-site mode इस्तेमाल करें।
5. Repository के **Actions** टैब में `Build Laila Android APK` workflow खोलें।
6. **Run workflow** दबाएं। Build पूरा होने दें।
7. सफल होने पर उसी run के नीचे **Artifacts** में `Laila3D-debug-apk` डाउनलोड करें।
8. ZIP artifact खोलें और `app-debug.apk` इंस्टॉल करें। Android पूछे तो इस स्रोत से इंस्टॉल की अनुमति दें।

## जरूरी बातें
- यह केवल शुरुआती debug APK बनाएगा, Play Store release नहीं।
- पहली build में इंटरनेट जरूरी है।
- ऐप में अभी basic 3D demo है; high-quality custom game avatar, असली कपड़ों के 3D models, पूर्ण offline AI, speech assistant, और call/message features अभी विकसित करने होंगे।
- Android की overlay permission अलग से देनी होगी। कुछ फोन/Android संस्करणों में background overlay पर सीमाएं होती हैं।
- Call recording Android/फोन निर्माता/देश के नियमों से सीमित हो सकती है।
