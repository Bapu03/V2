BOOMERANG BLASTER - GITHUB SE APK BANANE KA READY PROJECT

IS ZIP ME KYA HAI?
- www/index.html: Aapka Boomerang Blaster Professional v2 game
- package.json: Capacitor dependencies
- capacitor.config.json: Android app configuration
- .github/workflows/build-apk.yml: GitHub Actions APK builder

GITHUB PAR UPLOAD KARNE KA TARIKA (COMPUTER)
1. ZIP ko extract karo. Folder ke andar jao: Boomerang_Blaster_GitHub_APK
2. GitHub par apni repository kholo.
3. Add file > Upload files par click karo.
4. Is folder ke ANDAR ki sabhi files/folders select karke drag-and-drop karo.
   Dhyan: package.json aur capacitor.config.json repository ke root me hone chahiye.
   .github folder ko bhi upload karna zaroori hai. Hidden folder visible na ho to ZIP
   extract karne ke baad file picker me hidden files show karo, ya GitHub web par
   .github/workflows/build-apk.yml manually create karo.
5. Neeche Commit changes par click karo.
6. Repository me Actions tab kholo.
7. 'Build Boomerang Blaster APK' workflow select karo.
8. Agar automatic run start nahi hua, Run workflow > Run workflow click karo.
9. Green tick aane par workflow run kholo, neeche Artifacts section me
   'Boomerang-Blaster-APK' download karo.
10. Downloaded ZIP extract karo. Uske andar app-debug.apk milega.
11. APK ko phone me bhejo, open karo, aur zarurat pade to 'Install unknown apps'
    permission allow karke install karo.

IMPORTANT
- GitHub repository me ZIP file ko as-is upload mat karna. Pehle extract karo,
  phir extracted folder ke andar ki files upload karo.
- .github folder ka naam aur path bilkul same rehna chahiye:
  .github/workflows/build-apk.yml
- Pehli build me kuch minutes lag sakte hain.
- Ye debug/test APK hai. Public Play Store release ke liye signed release build alag se
  banana hoga.
- Game ka save browser/WebView local storage me rehta hai. App data clear ya app uninstall
  karne se save reset ho sakta hai.
- Actual Android phone par FPS, touch controls aur audio test karna zaroori hai.
