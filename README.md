# XamDataGrid セルの色をビューモデルのプロパティにバインドする方法

XamDataGrid のセルの背景色を、ビューモデル (データ項目) のプロパティにバインドするサンプルです。
`Field` の `CellBindings` に `CellBinding` を追加し、`CellValuePresenter` の `Background` を、データ項目の `Value1Color` にバインドします。

詳しい解説は、KB 記事「[XamDataGrid セルの色をビューモデルのプロパティにバインドする方法](https://kb.jp.infragistics.com/?p=6837)」を参照してください。

## ポイント

- [MainWindow.xaml](KB6837-SampleApp1/MainWindow.xaml): `Value1` フィールドの `CellBinding` で、セルの背景色を `DataItem.Value1Color` にバインドしています。
- [SampleDataItem.cs](KB6837-SampleApp1/Model/SampleDataItem.cs): セルの色を保持する `Value1Color` プロパティを持つデータ項目です。
- [MainWindowViewModel.cs](KB6837-SampleApp1/MainWindowViewModel.cs): ID が 1 の行は Pink、4 の行は LightGreen、それ以外は透明にするデータを作ります。

## 実行方法

Visual Studio でソリューション `KB6837-SampleApp1.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.8 で、Infragistics WPF 21.1 のアセンブリ (`InfragisticsWPF4.DataPresenter.v21.1` など) を参照しています。リポジトリにはアセンブリを含めていないので、Infragistics WPF をインストールしてから参照を解決してください。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
