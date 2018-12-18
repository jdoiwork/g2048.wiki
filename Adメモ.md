# Unity Avertisement
https://docs.unity3d.com/ScriptReference/Advertisements.Advertisement.Show.html

## 概要

`UnityEngine.Advertisements`を参照し、`static`メソッドの`Advertisement.Show`を呼ぶだけで、全画面広告が簡単に使える。

公式のShowメソッドのサンプルに使い方が全部載っているので見たほうがいい。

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

### コールバック

```c#

var so = new ShowOptions { resultCallback = (sr) => { /* ... */ } };

Advertisement.Show(so);

```

### コールバック結果

| ShowResult | 説明 | 
| --- | --- | 
| Failed | 広告の完了が失敗した |
| Skipped | 広告がスキップされた |
| Finished | 広告の完了が成功した |

