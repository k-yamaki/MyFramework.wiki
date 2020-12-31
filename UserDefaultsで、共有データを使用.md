ワークフレームを使用して、UserDaultsの共有データを使用  
  
1.UserDefaultsにApp Groupsを指定する

    // 共有のデータ領域を指定
    let userDefaults = UserDefaults(suiteName: "group.com.〜")  
2.後は、普通にUserDefaultsを使用  