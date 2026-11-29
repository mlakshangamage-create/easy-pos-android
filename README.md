# Easy POS Android

මෙය ඔබ ලබාදුන් Easy POS HTML app එක Android APK එකක් ලෙස build කිරීමට සකස් කළ GitHub project එකකි.

## APK එක හදාගන්න

1. GitHub වෙත ගොස් අලුත් repository එකක් සාදන්න. නම `easy-pos-android` ලෙස දාන්න.
2. මේ ZIP එක extract කරලා ඇතුළේ තියෙන සියලුම files/folders repository එකට upload කරන්න.
3. GitHub repository එකේ **Actions** tab එකට යන්න.
4. `Build Easy POS APK` workflow එක තෝරා **Run workflow** ඔබන්න. නැත්නම් `main` branch එකට files upload කළ විට build එක ස්වයංක්‍රීයව පටන් ගනී.
5. Build එක සාර්ථක වූ පසු workflow run එක විවෘත කර පහළ ඇති **Artifacts** යටතේ `easy-pos-apk` download කරන්න.
6. ZIP එක extract කර `app-debug.apk` file එක Android phone එකට ගෙන install කරන්න. අවශ්‍ය නම් Android Settings තුළින් browser/file manager සඳහා “Install unknown apps” අවසරය දෙන්න.

## වැදගත්

- මෙය debug APK එකකි; ඔබගේම phone එකට install කර පරීක්ෂා කිරීමට සුදුසුයි.
- App දත්ත phone එකේ app storage තුළ පවතී. Phone එක මාරු කිරීමට හෝ app එක uninstall කිරීමට පෙර app එකේ Backup බොත්තමෙන් JSON backup එකක් ගන්න.
- APK එක මේ project එකෙන්ම GitHub Actions හරහා build වේ; ZIP එක APK එකක් නොවේ.
