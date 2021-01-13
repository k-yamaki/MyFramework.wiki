# 複数のアプリでデータを共有する方法
データを保存する方法として、UserDefaults、CoreDataの２つの方法を説明します。  
UserDefaultsは、WindowsのINIファイルのようなデータ保存形式。設定情報など簡単な情報を保存するのに適しています。  
CoreDataは、Oracleのようなデータ保存形式。検索したり、並べ替えが簡単にできるので、大量のデータを処理するのに適しています。  
この２種類のデータを共有するため、AppGroupとFrameWorkを使います。  
AppGroupは、アプリ間でデータを共有する仕組みです。両方のアプリに同じApp Groupsを設定して、データ保存先にApp Groupsを設定するだけでデータを共有できます。
FrameWrokは、１つの処理をアプリで共有するための仕組みです。データを共有するため、それを扱うデータ操作も共有する事で、整合性を担保します。

フレームワークで、共有で使用する方法を説明。  
1.[SWIFTUIでライブラリを作成](https://github.com/k-yamaki/MyFramework/wiki/SWIFTUI%E3%81%A7%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA%E3%82%92%E4%BD%9C%E6%88%90)  
2.[UserDefaultsで、共有データを使用](https://github.com/k-yamaki/MyFramework/wiki/UserDefaults%E3%81%A7%E3%80%81%E5%85%B1%E6%9C%89%E3%83%87%E3%83%BC%E3%82%BF%E3%82%92%E4%BD%BF%E7%94%A8)  