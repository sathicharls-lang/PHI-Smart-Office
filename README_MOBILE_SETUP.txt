PHI Smart Office — 100% தனிப்பட்ட (Private) Android & iOS ஆப் வழிகாட்டி
========================================================================

1. **GitHub களஞ்சியத்தை Private ஆக்குங்கள்:**
   GitHub -> Settings -> Danger Zone -> Change repository visibility -> Make private.
   இதனால் உங்கள் கோடும் ஆப்பும் இணையத்தில் வேறு எவருக்கும் தெரியாது!

2. **தனிப்பட்ட Android Phone & Tab APK உருவாக்குங்கள்:**
   இந்த ZIP கோப்பை Extract செய்து (`.github` போல்டர் உட்பட) உங்கள் Private GitHub
   களஞ்சியத்தில் Upload செய்யுங்கள். GitHub Actions தானாகவே `PHI-Smart-Office.apk`
   உருவாக்கும் — இதில் பொது இணைய முகவரி எதுவும் இல்லை; உங்கள் போன் & டேபில்
   மட்டுமே Offline-இலும் Google Drive Sync-உடனும் இயங்கும்.

3. **பொது இணையத்தில் (GitHub Pages) வைக்க நேர்ந்தால்:**
   ஆப்பில் உள்ள `🔐 AES-256 முழு ஆப் குறியாக்கப் பூட்டு` மூலம் Master Password
   கொடுத்துப் பூட்டிய கோப்பை மட்டுமே `index.html` ஆக Upload செய்யுங்கள்.

4. **Apps Script Secret Key பாதுகாப்பு:**
   Apps Script-இல் `PHI_SECRET_KEY = 'உங்கள்_ரகசிய_குறியீடு'` எனச் சேர்த்து,
   ஆப்பின் `☁️` அமைப்புகளில் அதே ரகசியக் குறியீட்டை உள்ளிட்டுச் சேமிக்கவும்.
