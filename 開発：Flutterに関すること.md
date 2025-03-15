# 開発に関すること
### デバック方法
#### Chromeでのデバック
```
//基本的にこっち
 flutter run -d chrome
//fvmを使っている場合 
 fvm flutter run -d chrome 
```
#### Androidのデバック 
右下にエミュレーターを選択 写真と同じような名前とは限りません
<img width="728" alt="スクリーンショット 2025-03-15 14 50 05" src="https://github.com/user-attachments/assets/425dce46-4a39-4d68-af7f-2c3af6791f9b" />

```
//基本的にこっち
 flutter run 
//fvmを使っている場合 
 fvm flutter run 
```

### パッケージ
[パッケージ検索](https://pub.dev/)
```bash
//fvmを使ってない場合
flutter pub add [パッケージ名] 
//fvmを使っている場合
fvm flutter pub add [パッケージ名]  
```
### Flutterのコマンド一覧
```bash
Flutter run key commands.
r Hot reload. 🔥🔥🔥
R Hot restart.
h List all available interactive commands.
d Detach (terminate "flutter run" but leave application running).
c Clear the screen
q Quit (terminate the application on the device).
```