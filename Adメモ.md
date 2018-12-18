# Unity Avertisement
https://docs.unity3d.com/ScriptReference/Advertisements.Advertisement.Show.html

## 全画面広告

`UnityEngine.Advertisementsを参照し、staticメソッドのAdvertisement.Showを呼ぶだけで簡単に使える。`

## 使い方

### namespace指定
```c#
using UnityEngine.Advertisements;
```

### 広告の表示
```c#
public void ShowAd()
{
  Advertisement.Show();
}
```