# gdcやldcでビルドする
色々と無保証ですが
## gdc
- gdc >= 6.1.1-1
- libgphpbos >= 6.1.1-1

## ldc
- ldc >= 0.17.1-1
- liblphobos >= 0.17.1-1

##すること
Kanity/LuaD/dub.jsonに追記<br>
`"lflags":["(Kanityへのフルパス)/LuaD/(luaのライブラリへのパス(環境に合ったものを選択))"] `