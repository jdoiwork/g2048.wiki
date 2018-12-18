# Unity Avertisement
https://docs.unity3d.com/ScriptReference/Advertisements.Advertisement.Show.html

## 概要

`UnityEngine.Advertisementsを参照し、staticメソッドのAdvertisement.Showを呼ぶだけで、全画面広告が簡単に使える。`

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