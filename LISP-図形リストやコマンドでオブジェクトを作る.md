[LISPでオブジェクトを作る](https://github.com/CMasami/cad_public/blob/main/lisp/database.lsp)

# テーブルレコードの作成

## APPIDアプリケーション ID

アプリケーションID登録のための regapp 関数を使う

`    (regapp "TEST")`

## BLOCK_RECORD ブロック レコード

BLOCK ブロック内の図形 ENDBLK を続けて entmake する

ブロックの置き換えも同じ方法で行う
 
## DIMSTYLE 寸法スタイル

DXF名と寸法スタイル名のみ指定して entmake すると、IJCADでは Standard 寸法スタイルと同じものが作られる

`(entmake '((0 . "DIMSTYLE")(2 . "TEST")`

## LAYER 画層

DXF名と画層名のみ指定して entmake すると、白、実線、標準線幅、ロックなし、フリーズなしの画層を作る

`(entmake '((0 . "LAYER")(2 . "TEST")`

## LTYPE 線種

線種パターンを指定しないと実線ができる

`(entmake '((0 . "LTYPE")(2 . "TEST")(73 . 2)(40 . 18.0)(49 . 12.0)(49 . -6.0)))`

## STYLE 文字スタイル

シェイプフォントとビッグフォントを指定する

`(entmake '((0 . "STYLE")(2 . "TEST")(3 . "exthalf2.shx")(4 . "extfont2.shx")))`

TrueTypeフォントを指定する。IJCAD は TTF/TTCファイルを指定する必要あり。

`(entmake '((0 . "STYLE")(2 . "TTF")(3 . "MSGothic.ttc")(-3 ("ACAD" (1000 . "MS Gothic")(1071 . 0)))))`

## UCS ユーザ座標系

UCS原点、X方向、Y方向を指定しないとWCSと同じものができる。

`(entmake '((0 . "UCS")(2 . "TEST")(10 0.0 0.0 0.0)(11 0.0 1.0 0.0)(12 1.0 0.0 0.0)))`

## VIEW ビュー

現在の表示画面を名前の付いたビュー TESTとして保存するなら次のようにする

`(command "-VIEW" "Save" "TEST")`

## VPORT タイルビューポート

名前のついたタイルビューポートはコマンドで作ったほうがよい

`(command "VPORTS" "2" "V" "VPORTS" "S" "TEST" "VPORTS" "SI")`

# 図形の作成
# 非図形オブジェクトの作成

