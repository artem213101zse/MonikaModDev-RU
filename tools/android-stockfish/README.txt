Stockfish для Android-сборки MAS
================================

Это готовые ELF-бинарники (arm64-v8a и x86_64), упакованные как
libstockfish.so. На Android 10+ исполнять файлы из getFilesDir() нельзя
(noexec), поэтому движок должен попасть в nativeLibraryDir APK:

  rapt/project/app/src/main/jniLibs/<abi>/libstockfish.so
  rapt/prototype/app/src/main/jniLibs/<abi>/libstockfish.so

Установка в живой SDK (рекомендуется):
  C:\Users\admin\Documents\mas-bios-rapt\install-stockfish-jni.bat

Или вручную скопируйте so в jniLibs до сборки APK.
В git mas-bios-rapt бинарники не хранятся (*.so / jniLibs в .gitignore);
copy-to-sdk.bat их тоже не трогает и не затирает.

Игра ищет ANDROID_NATIVE_LIBDIR/libstockfish.so (переменная из
nativeLibraryDir, выставляется в PythonSDLActivity). 32-битный ARM
(armeabi-v7a) не включён.

Сохранённые партии и PGN по-прежнему лежат в папке данных chess_games.