# Hello プロジェクト
"Hello World" とコンソール表示するだけのコマンドを、LISP, C#, C++ で作成しました。
"Hello World" とメッセージボックスに表示するだけのコマンドを、LISP, C#, C++ で作成しました。

APPLOADコマンドのヒストリー機能では以前にロードしたプログラムのパスが保持されるのでテストに便利です。
![image](https://github.com/CMasami/cad_public/assets/75966289/b7f75f96-5d2a-4b4d-9580-6934286b9e00)

## LISPの場合
[hello.lsp](https://github.com/CMasami/cad_public/blob/main/lisp/hello.lsp)
1. APPLOADコマンドでHello.lspファイルをロードします。
1. HELLO コマンドを実行します。
1. HELLOMSG コマンドを実行します。

![image](https://github.com/CMasami/cad_public/assets/75966289/8be4b66f-d487-41e4-be3c-01619be0f75c)

LISPのソースファイルは拡張子 .LSP です。
ダイアログボックス定義ファイルの拡張子は .DCL です。
どちらも日本語ならシフトJISのテキストファイルとして作成します。

## C#の場合
[hellocsプロジェクト](https://github.com/CMasami/cad_public/tree/main/csharp/hellocs)
1. APPLOADコマンドでHelloCS.dllファイルをロードします。
1. CSHELLO コマンドを実行します。
1. CSHELLOMSG コマンドを実行します。

![image](https://github.com/CMasami/cad_public/assets/75966289/0b99b463-2990-4c67-b142-87c6f018b573)

C#やVB.NetなどMicrosoft .Net Framework version 4.8 を使ったクラスライブラリのプロジェクトを作成します。

AutoCADは、AcMgd.dll, AcCoreMgd.dll, AcDbMgd.dll への参照が必要です。ローカルコピーは不要です。

IJCAD 2024は、GcMgd.dll, GcCoreMgd.dll, GcDbMgd.dll への参照が必要です。ローカルコピーは不要です。

ARESは、TD_Mgd.dll, FxCoreMgd.dll への参照が必要です。ローカルコピーは不要です。

名前空間を次のように宣言しておくと便利です。

> using Itjp.Ijcad.ApplicationServices;
> 
> using Itjp.Ijcad.DatabaseServices;
> 
> using Itjp.Ijcad.EditorInput;
> 
> using Itjp.Ijcad.Runtime;

AutoCADなら、Autodesk.AutoCAD.ApplicationServices などです。
ARESは、Teigha.ApplicationServices などになります。 

クラスライブラリのスケルトンコードはそのまま使います。

コマンドとして公開する手続きを含むクラスは public にする必要があります。

コマンドとして公開する手続き（関数）は public にする必要があります。

関数には、CommandMethod 属性が必要になります。

>  [CommandMethod("CSHELLO")]
>
>  public void cmdCsHello()

Application のインスタンスからアクティブなドキュメント（図面）のインスタンスを取得して、
ドキュメントが持っているエディターやデータベースのインスタンスを操作するのが基本です。

## C++の場合
[grxhelloプロジェクト](https://github.com/CMasami/cad_public/tree/main/cpp/GrxHello)
1. APPLOADコマンドでGrxHello.grxファイルをロードします。
1. HELLOWORLD コマンドを実行します。
1. HELLODLG コマンドを実行します。bjec

![image](https://github.com/CMasami/cad_public/assets/75966289/8d9fa693-3fa9-4468-a2fb-bca6569c4548)

ダイナミックライブラリの C++ プロジェクトを用意します。

ObjectARXの AcUiDialog クラスなど MFCベースのユーザーインタフェースクラスを使う場合、MFC の拡張ダイナミックライブラリ
が推奨されますが、それらを使わない場合は、CApplication クラスの派生クラスを使う、MFC の通常のダイナミックライブラリでも、
MFC を使わないダイナミックライブラリでも構いません。

CADがAPPLOADコマンドで ARX/GRX/FRX ファイルをロードすると、最初に AcRxEntryPoint() 関数を呼び出します。
AcRxEntryPoint() にはアプリケーションの初期化、アプリケーションの終了前、ドキュメントを開いたとき、ドキュメントを閉じるときに
異なる通知がくるので、それを処理します。

アプリケーションの初期化では、アプリケーションファイルに実装されている、コマンドや、カスタム図形クラスを登録します。

アプリケーションの終了時には、アプリケーションファイルに実装されている、コマンドや、カスタム図形クラスの登録を解除します。

登録されたコマンドや、カスタム図形クラスは、CADの一部としていつでも利用できるようになります。

HELLOWORLDコマンドや、HELLODLG コマンドを実行してください。

AutoCAD の ARX、IJCAD の GRX、ARES の FRX について、コンパイルやリンクの設定をまとめたプロパティシートファイルがあるので、
それを DLL のプロジェクトファイルに追加すると簡単に設定できるようになります。

[AutoCAD 2021 プロパティシート](https://github.com/CMasami/cad_public/blob/main/cpp/sdk/acad2021.props)

[IJCAD 2024 プロパティシート](https://github.com/CMasami/cad_public/blob/main/cpp/sdk/smx_arx.props)

[ARES 2025 プロパティシート](https://github.com/CMasami/cad_public/blob/main/cpp/sdk/fxarx.props)


