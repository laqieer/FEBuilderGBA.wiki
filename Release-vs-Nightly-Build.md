# Release vs Nightly Build
## Difference
- Release: built from tags
- Nightly Build: built from latest code changes

## What each build contains
A tagged **Release** attaches every platform package: the Windows WinForms `.zip`, per-RID CLI + Avalonia desktop bundles (Linux / macOS / Windows), the native **[Android](Native-Android)** APK, and the native **[iOS](Native-iOS)** unsigned `.ipa` (a soft/advisory asset — attached when the macOS build succeeds). The **Nightly Build** is the Windows core artifact only.
## URL
|URL Region|Release|Nightly Build|
|---|---|---|
|Global|https://github.com/laqieer/FEBuilderGBA/releases/latest|https://nightly.link/laqieer/FEBuilderGBA/workflows/msbuild/master|
|China mainland|https://gitee.com/laqieer/FEBuilderGBA/releases/latest|https://gitee.com/laqieer/FEBuilderGBA/gitee_go/pipelines?tab=release|
## Auto Updater
*Note: auto updater only supports China mainland URL of Release instead of Nightly Build, so you need to update manually from China mainland URL of Nightly Build.*
|UI Language|Switch between Release & Nightly Build|Switch Release URL Region|
|---|---|---|
|English|![image](https://github.com/user-attachments/assets/2d5ef0c8-d8d2-4395-a576-7cf30e55a5f1)|![image](https://github.com/user-attachments/assets/84f37326-1449-4c68-be8d-8c5ac9ce2285)|
|日本語|![image](https://github.com/user-attachments/assets/d8773aa2-2d99-40d7-b3f8-20db69700324)|![image](https://github.com/user-attachments/assets/6f9ea2c2-261c-4dcb-8b7c-ec81b33d92d4)|
|中文|![image](https://github.com/user-attachments/assets/99e3f8d4-7b03-45fb-9413-fe2d6f63ece1)|![image](https://github.com/user-attachments/assets/92ae29f8-c841-41e7-999b-18705df7ed75)|




