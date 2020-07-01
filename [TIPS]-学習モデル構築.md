
## バイオリンプロット

利用目的：データの分布の密度を確認

> 四分位点と中央値にフォーカスしたい場合はboxplot，分布の形や多峰性を見たい場合はviolinplotが便利かもしれません．
> どちらにしても，データ間の相関関係を考慮せず独立変数として見た場合のデータの可視化には便利です．
https://qiita.com/TomHortons/items/5b585a6860ff5ccd5ba5

コード

```
import matplotlib.pyplot as plt
import seaborn as sns

plt.rcParams['figure.figsize'] = (15, 12)
sns.violinplot(data_2016['Happiness Score'], data_2016['Region'])
plt.show()
```