# 第4章 变形

<img src="https://imgconvert.csdnimg.cn/aHR0cHM6Ly9tbWJpei5xcGljLmNuL21tYml6X3BuZy92STluWWU5NGZzSEh2aWE5cll3NjFuSFVKV1hscFZET2JJT0hhOGs0R1hDQ2dMR3prbzcxQ0FmaHJyb3RSbjF4OTlaN2lhRUtuUk9KdXpBYzVEYmowRXRBLzY0MA?x-oss-process=image/format,png">
<br>
向红花同学学习，∠(°ゝ°)（抽象的敬礼表情...）

---
```python
import numpy as np
import pandas as pd
df = pd.read_csv('D:\Python小组\joyful-pandas-master\data/table.csv')
df.head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>School</th>
      <th>Class</th>
      <th>ID</th>
      <th>Gender</th>
      <th>Address</th>
      <th>Height</th>
      <th>Weight</th>
      <th>Math</th>
      <th>Physics</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>S_1</td>
      <td>C_1</td>
      <td>1101</td>
      <td>M</td>
      <td>street_1</td>
      <td>173</td>
      <td>63</td>
      <td>34.0</td>
      <td>A+</td>
    </tr>
    <tr>
      <th>1</th>
      <td>S_1</td>
      <td>C_1</td>
      <td>1102</td>
      <td>NaN</td>
      <td>street_2</td>
      <td>192</td>
      <td>73</td>
      <td>32.5</td>
      <td>B+</td>
    </tr>
    <tr>
      <th>2</th>
      <td>S_1</td>
      <td>C_1</td>
      <td>1103</td>
      <td>M</td>
      <td>street_2</td>
      <td>186</td>
      <td>82</td>
      <td>87.2</td>
      <td>B+</td>
    </tr>
    <tr>
      <th>3</th>
      <td>S_1</td>
      <td>C_1</td>
      <td>1104</td>
      <td>F</td>
      <td>street_2</td>
      <td>167</td>
      <td>81</td>
      <td>80.4</td>
      <td>B-</td>
    </tr>
    <tr>
      <th>4</th>
      <td>S_1</td>
      <td>C_1</td>
      <td>1105</td>
      <td>F</td>
      <td>street_4</td>
      <td>159</td>
      <td>64</td>
      <td>84.8</td>
      <td>B+</td>
    </tr>
  </tbody>
</table>

</div>



## 一、透视表

### 1. pivot

可以把两列按照类别和值的不同，重新划分成新的列。下面这两列


```python
df.pivot(index='ID',columns='Gender',values='Height').head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>Gender</th>
      <th>NaN</th>
      <th>F</th>
      <th>M</th>
    </tr>
    <tr>
      <th>ID</th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>1101</th>
      <td>NaN</td>
      <td>NaN</td>
      <td>173.0</td>
    </tr>
    <tr>
      <th>1102</th>
      <td>192.0</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>1103</th>
      <td>NaN</td>
      <td>NaN</td>
      <td>186.0</td>
    </tr>
    <tr>
      <th>1104</th>
      <td>NaN</td>
      <td>167.0</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>1105</th>
      <td>NaN</td>
      <td>159.0</td>
      <td>NaN</td>
    </tr>
  </tbody>
</table>

</div>



#### 然而pivot函数具有很强的局限性，除了功能上较少之外，还不允许values中出现重复的行列索引对（pair），例如下面的语句就会报错：


```python
#df.pivot(index='School',columns='Gender',values='Height').head()
```

#### 因此，更多的时候会选择使用强大的pivot_table函数

### 2. pivot_table

#### 首先，再现上面的操作：


```python
pd.pivot_table(df,index='ID',columns='Gender',values='Height').head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>Gender</th>
      <th>F</th>
      <th>M</th>
    </tr>
    <tr>
      <th>ID</th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>1101</th>
      <td>NaN</td>
      <td>173.0</td>
    </tr>
    <tr>
      <th>1103</th>
      <td>NaN</td>
      <td>186.0</td>
    </tr>
    <tr>
      <th>1104</th>
      <td>167.0</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>1105</th>
      <td>159.0</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>1201</th>
      <td>NaN</td>
      <td>188.0</td>
    </tr>
  </tbody>
</table>

</div>



#### 由于功能更多，速度上自然是比不上原来的pivot函数：


```python
%timeit df.pivot(index='ID',columns='Gender',values='Height')
%timeit pd.pivot_table(df,index='ID',columns='Gender',values='Height')
```

    2.55 ms ± 230 µs per loop (mean ± std. dev. of 7 runs, 100 loops each)
    9.78 ms ± 411 µs per loop (mean ± std. dev. of 7 runs, 100 loops each)


#### Pandas中提供了各种选项，下面介绍常用参数：

#### ① aggfunc：对组内进行聚合统计，可传入各类函数，默认为'mean'


```python
pd.pivot_table(df,index='School',columns='Gender',values='Height',aggfunc=['mean','sum']).head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr>
      <th></th>
      <th colspan="2" halign="left">mean</th>
      <th colspan="2" halign="left">sum</th>
    </tr>
    <tr>
      <th>Gender</th>
      <th>F</th>
      <th>M</th>
      <th>F</th>
      <th>M</th>
    </tr>
    <tr>
      <th>School</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>S_1</th>
      <td>170.428571</td>
      <td>178.714286</td>
      <td>1193</td>
      <td>1251</td>
    </tr>
    <tr>
      <th>S_2</th>
      <td>173.727273</td>
      <td>172.000000</td>
      <td>1911</td>
      <td>1548</td>
    </tr>
  </tbody>
</table>

</div>



#### ② margins：汇总边际状态

其功能是在①的基础上，添加了一个All值。


```python
pd.pivot_table(df,index='School',columns='Gender',values='Height',aggfunc=['mean','sum'],margins=True).head()
#margins_name可以设置名字，默认为'All'
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr>
      <th></th>
      <th colspan="3" halign="left">mean</th>
      <th colspan="3" halign="left">sum</th>
    </tr>
    <tr>
      <th>Gender</th>
      <th>F</th>
      <th>M</th>
      <th>All</th>
      <th>F</th>
      <th>M</th>
      <th>All</th>
    </tr>
    <tr>
      <th>School</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>S_1</th>
      <td>170.428571</td>
      <td>178.714286</td>
      <td>174.571429</td>
      <td>1193</td>
      <td>1251</td>
      <td>2444</td>
    </tr>
    <tr>
      <th>S_2</th>
      <td>173.727273</td>
      <td>172.000000</td>
      <td>172.950000</td>
      <td>1911</td>
      <td>1548</td>
      <td>3459</td>
    </tr>
    <tr>
      <th>All</th>
      <td>172.444444</td>
      <td>174.937500</td>
      <td>173.617647</td>
      <td>3104</td>
      <td>2799</td>
      <td>5903</td>
    </tr>
  </tbody>
</table>

</div>



#### ③ 行、列、值都可以为多级


```python
pd.pivot_table(df,index=['School','Class'],
               columns=['Gender','Address'],
               values=['Height','Weight'])
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr>
      <th></th>
      <th></th>
      <th colspan="10" halign="left">Height</th>
      <th>...</th>
      <th colspan="10" halign="left">Weight</th>
    </tr>
    <tr>
      <th></th>
      <th>Gender</th>
      <th colspan="6" halign="left">F</th>
      <th colspan="4" halign="left">M</th>
      <th>...</th>
      <th colspan="4" halign="left">F</th>
      <th colspan="6" halign="left">M</th>
    </tr>
    <tr>
      <th></th>
      <th>Address</th>
      <th>street_1</th>
      <th>street_2</th>
      <th>street_4</th>
      <th>street_5</th>
      <th>street_6</th>
      <th>street_7</th>
      <th>street_1</th>
      <th>street_2</th>
      <th>street_4</th>
      <th>street_5</th>
      <th>...</th>
      <th>street_4</th>
      <th>street_5</th>
      <th>street_6</th>
      <th>street_7</th>
      <th>street_1</th>
      <th>street_2</th>
      <th>street_4</th>
      <th>street_5</th>
      <th>street_6</th>
      <th>street_7</th>
    </tr>
    <tr>
      <th>School</th>
      <th>Class</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th rowspan="3" valign="top">S_1</th>
      <th>C_1</th>
      <td>NaN</td>
      <td>167.0</td>
      <td>159.0</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>173.0</td>
      <td>186.0</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>...</td>
      <td>64.0</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>63.0</td>
      <td>82.0</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>C_2</th>
      <td>NaN</td>
      <td>NaN</td>
      <td>176.0</td>
      <td>162.0</td>
      <td>167.0</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>188.0</td>
      <td>...</td>
      <td>94.0</td>
      <td>63.0</td>
      <td>63.0</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>68.0</td>
      <td>53.0</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>C_3</th>
      <td>175.0</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>187.0</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>195.0</td>
      <td>161.0</td>
      <td>NaN</td>
      <td>...</td>
      <td>NaN</td>
      <td>69.0</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>70.0</td>
      <td>68.0</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>82.0</td>
    </tr>
    <tr>
      <th rowspan="4" valign="top">S_2</th>
      <th>C_1</th>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>159.0</td>
      <td>161.0</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>163.5</td>
      <td>NaN</td>
      <td>...</td>
      <td>NaN</td>
      <td>97.0</td>
      <td>61.0</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>71.0</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>84.0</td>
    </tr>
    <tr>
      <th>C_2</th>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>188.5</td>
      <td>175.0</td>
      <td>NaN</td>
      <td>155.0</td>
      <td>193.0</td>
      <td>...</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>76.5</td>
      <td>74.0</td>
      <td>NaN</td>
      <td>91.0</td>
      <td>100.0</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>C_3</th>
      <td>NaN</td>
      <td>NaN</td>
      <td>157.0</td>
      <td>NaN</td>
      <td>164.0</td>
      <td>190.0</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>187.0</td>
      <td>171.0</td>
      <td>...</td>
      <td>78.0</td>
      <td>NaN</td>
      <td>81.0</td>
      <td>99.0</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>73.0</td>
      <td>88.0</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>C_4</th>
      <td>NaN</td>
      <td>176.0</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>175.5</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>...</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>57.0</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>82.0</td>
    </tr>
  </tbody>
</table>
<p>7 rows × 24 columns</p>

</div>



感觉并不是很清晰，在这里就不展示了。

### 3. crosstab（交叉表）

#### 交叉表是一种特殊的透视表，典型的用途如分组统计，如现在想要统计关于街道和性别分组的频数：


```python
pd.crosstab(index=df['Address'],columns=df['Gender'])
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>Gender</th>
      <th>F</th>
      <th>M</th>
    </tr>
    <tr>
      <th>Address</th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>street_1</th>
      <td>1</td>
      <td>2</td>
    </tr>
    <tr>
      <th>street_2</th>
      <td>3</td>
      <td>2</td>
    </tr>
    <tr>
      <th>street_4</th>
      <td>3</td>
      <td>5</td>
    </tr>
    <tr>
      <th>street_5</th>
      <td>3</td>
      <td>3</td>
    </tr>
    <tr>
      <th>street_6</th>
      <td>5</td>
      <td>1</td>
    </tr>
    <tr>
      <th>street_7</th>
      <td>3</td>
      <td>3</td>
    </tr>
  </tbody>
</table>

</div>



#### ① values和aggfunc：分组对某些数据进行聚合操作，这两个参数必须成对出现


```python
pd.crosstab(index=df['Address'],columns=df['Gender'],
            values=np.random.randint(1,20,df.shape[0]),aggfunc='min')
#默认参数等于如下方法：
#pd.crosstab(index=df['Address'],columns=df['Gender'],values=1,aggfunc='count')
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>Gender</th>
      <th>F</th>
      <th>M</th>
    </tr>
    <tr>
      <th>Address</th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>street_1</th>
      <td>18</td>
      <td>1</td>
    </tr>
    <tr>
      <th>street_2</th>
      <td>1</td>
      <td>7</td>
    </tr>
    <tr>
      <th>street_4</th>
      <td>9</td>
      <td>1</td>
    </tr>
    <tr>
      <th>street_5</th>
      <td>6</td>
      <td>1</td>
    </tr>
    <tr>
      <th>street_6</th>
      <td>2</td>
      <td>8</td>
    </tr>
    <tr>
      <th>street_7</th>
      <td>4</td>
      <td>4</td>
    </tr>
  </tbody>
</table>

</div>



#### ② 除了边际参数margins外，还引入了normalize参数，可选'all','index','columns'参数值


```python
pd.crosstab(index=df['Address'],columns=df['Gender'],normalize='all',margins=True)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>Gender</th>
      <th>F</th>
      <th>M</th>
      <th>All</th>
    </tr>
    <tr>
      <th>Address</th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>street_1</th>
      <td>0.029412</td>
      <td>0.058824</td>
      <td>0.088235</td>
    </tr>
    <tr>
      <th>street_2</th>
      <td>0.088235</td>
      <td>0.058824</td>
      <td>0.147059</td>
    </tr>
    <tr>
      <th>street_4</th>
      <td>0.088235</td>
      <td>0.147059</td>
      <td>0.235294</td>
    </tr>
    <tr>
      <th>street_5</th>
      <td>0.088235</td>
      <td>0.088235</td>
      <td>0.176471</td>
    </tr>
    <tr>
      <th>street_6</th>
      <td>0.147059</td>
      <td>0.029412</td>
      <td>0.176471</td>
    </tr>
    <tr>
      <th>street_7</th>
      <td>0.088235</td>
      <td>0.088235</td>
      <td>0.176471</td>
    </tr>
    <tr>
      <th>All</th>
      <td>0.529412</td>
      <td>0.470588</td>
      <td>1.000000</td>
    </tr>
  </tbody>
</table>

</div>



## 二、其他变形方法

### 1. melt

#### melt函数可以认为是pivot函数的逆操作，将unstacked状态的数据，压缩成stacked，使“宽”的DataFrame变“窄”


```python
df_m = df[['ID','Gender','Math']]
df_m.head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>ID</th>
      <th>Gender</th>
      <th>Math</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1101</td>
      <td>M</td>
      <td>34.0</td>
    </tr>
    <tr>
      <th>1</th>
      <td>1102</td>
      <td>NaN</td>
      <td>32.5</td>
    </tr>
    <tr>
      <th>2</th>
      <td>1103</td>
      <td>M</td>
      <td>87.2</td>
    </tr>
    <tr>
      <th>3</th>
      <td>1104</td>
      <td>F</td>
      <td>80.4</td>
    </tr>
    <tr>
      <th>4</th>
      <td>1105</td>
      <td>F</td>
      <td>84.8</td>
    </tr>
  </tbody>
</table>

</div>




```python
df.pivot(index='ID',columns='Gender',values='Math').head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>Gender</th>
      <th>NaN</th>
      <th>F</th>
      <th>M</th>
    </tr>
    <tr>
      <th>ID</th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>1101</th>
      <td>NaN</td>
      <td>NaN</td>
      <td>34.0</td>
    </tr>
    <tr>
      <th>1102</th>
      <td>32.5</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>1103</th>
      <td>NaN</td>
      <td>NaN</td>
      <td>87.2</td>
    </tr>
    <tr>
      <th>1104</th>
      <td>NaN</td>
      <td>80.4</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>1105</th>
      <td>NaN</td>
      <td>84.8</td>
      <td>NaN</td>
    </tr>
  </tbody>
</table>

</div>



#### melt函数中的id_vars表示需要保留的列，value_vars表示需要stack的一组列


```python
pivoted = df.pivot(index='ID',columns='Gender',values='Math')
result = pivoted.reset_index().melt(id_vars=['ID'],value_vars=['F','M'],value_name='Math')\
                     .dropna().set_index('ID').sort_index()
#检验是否与展开前的df相同，可以分别将这些链式方法的中间步骤展开，看看是什么结果
result.equals(df_m.set_index('ID'))
```

### 2. 压缩与展开

#### （1）stack：这是最基础的变形函数，总共只有两个参数：level和dropna


```python
df_s = pd.pivot_table(df,index=['Class','ID'],columns='Gender',values=['Height','Weight'])
df_s.groupby('Class').head(2)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr>
      <th></th>
      <th></th>
      <th colspan="2" halign="left">Height</th>
      <th colspan="2" halign="left">Weight</th>
    </tr>
    <tr>
      <th></th>
      <th>Gender</th>
      <th>F</th>
      <th>M</th>
      <th>F</th>
      <th>M</th>
    </tr>
    <tr>
      <th>Class</th>
      <th>ID</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th rowspan="2" valign="top">C_1</th>
      <th>1101</th>
      <td>NaN</td>
      <td>173.0</td>
      <td>NaN</td>
      <td>63.0</td>
    </tr>
    <tr>
      <th>1103</th>
      <td>NaN</td>
      <td>186.0</td>
      <td>NaN</td>
      <td>82.0</td>
    </tr>
    <tr>
      <th rowspan="2" valign="top">C_2</th>
      <th>1201</th>
      <td>NaN</td>
      <td>188.0</td>
      <td>NaN</td>
      <td>68.0</td>
    </tr>
    <tr>
      <th>1202</th>
      <td>176.0</td>
      <td>NaN</td>
      <td>94.0</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th rowspan="2" valign="top">C_3</th>
      <th>1301</th>
      <td>NaN</td>
      <td>161.0</td>
      <td>NaN</td>
      <td>68.0</td>
    </tr>
    <tr>
      <th>1302</th>
      <td>175.0</td>
      <td>NaN</td>
      <td>57.0</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th rowspan="2" valign="top">C_4</th>
      <th>2401</th>
      <td>192.0</td>
      <td>NaN</td>
      <td>62.0</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>2402</th>
      <td>NaN</td>
      <td>166.0</td>
      <td>NaN</td>
      <td>82.0</td>
    </tr>
  </tbody>
</table>

</div>




```python
df_stacked = df_s.stack()
df_stacked.groupby('Class').head(2)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th></th>
      <th></th>
      <th>Height</th>
      <th>Weight</th>
    </tr>
    <tr>
      <th>Class</th>
      <th>ID</th>
      <th>Gender</th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th rowspan="2" valign="top">C_1</th>
      <th>1101</th>
      <th>M</th>
      <td>173.0</td>
      <td>63.0</td>
    </tr>
    <tr>
      <th>1103</th>
      <th>M</th>
      <td>186.0</td>
      <td>82.0</td>
    </tr>
    <tr>
      <th rowspan="2" valign="top">C_2</th>
      <th>1201</th>
      <th>M</th>
      <td>188.0</td>
      <td>68.0</td>
    </tr>
    <tr>
      <th>1202</th>
      <th>F</th>
      <td>176.0</td>
      <td>94.0</td>
    </tr>
    <tr>
      <th rowspan="2" valign="top">C_3</th>
      <th>1301</th>
      <th>M</th>
      <td>161.0</td>
      <td>68.0</td>
    </tr>
    <tr>
      <th>1302</th>
      <th>F</th>
      <td>175.0</td>
      <td>57.0</td>
    </tr>
    <tr>
      <th rowspan="2" valign="top">C_4</th>
      <th>2401</th>
      <th>F</th>
      <td>192.0</td>
      <td>62.0</td>
    </tr>
    <tr>
      <th>2402</th>
      <th>M</th>
      <td>166.0</td>
      <td>82.0</td>
    </tr>
  </tbody>
</table>

</div>



#### stack函数可以看做将横向的索引放到纵向，因此功能类似与melt，参数level可指定变化的列索引是哪一层（或哪几层，需要列表）


```python
df_stacked = df_s.stack(0)
df_stacked.groupby('Class').head(2)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th></th>
      <th>Gender</th>
      <th>F</th>
      <th>M</th>
    </tr>
    <tr>
      <th>Class</th>
      <th>ID</th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th rowspan="2" valign="top">C_1</th>
      <th rowspan="2" valign="top">1101</th>
      <th>Height</th>
      <td>NaN</td>
      <td>173.0</td>
    </tr>
    <tr>
      <th>Weight</th>
      <td>NaN</td>
      <td>63.0</td>
    </tr>
    <tr>
      <th rowspan="2" valign="top">C_2</th>
      <th rowspan="2" valign="top">1201</th>
      <th>Height</th>
      <td>NaN</td>
      <td>188.0</td>
    </tr>
    <tr>
      <th>Weight</th>
      <td>NaN</td>
      <td>68.0</td>
    </tr>
    <tr>
      <th rowspan="2" valign="top">C_3</th>
      <th rowspan="2" valign="top">1301</th>
      <th>Height</th>
      <td>NaN</td>
      <td>161.0</td>
    </tr>
    <tr>
      <th>Weight</th>
      <td>NaN</td>
      <td>68.0</td>
    </tr>
    <tr>
      <th rowspan="2" valign="top">C_4</th>
      <th rowspan="2" valign="top">2401</th>
      <th>Height</th>
      <td>192.0</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>Weight</th>
      <td>62.0</td>
      <td>NaN</td>
    </tr>
  </tbody>
</table>

</div>



#### (2) unstack：stack的逆函数，功能上类似于pivot_table


```python
df_stacked.head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th></th>
      <th>Gender</th>
      <th>F</th>
      <th>M</th>
    </tr>
    <tr>
      <th>Class</th>
      <th>ID</th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th rowspan="5" valign="top">C_1</th>
      <th rowspan="2" valign="top">1101</th>
      <th>Height</th>
      <td>NaN</td>
      <td>173.0</td>
    </tr>
    <tr>
      <th>Weight</th>
      <td>NaN</td>
      <td>63.0</td>
    </tr>
    <tr>
      <th rowspan="2" valign="top">1103</th>
      <th>Height</th>
      <td>NaN</td>
      <td>186.0</td>
    </tr>
    <tr>
      <th>Weight</th>
      <td>NaN</td>
      <td>82.0</td>
    </tr>
    <tr>
      <th>1104</th>
      <th>Height</th>
      <td>167.0</td>
      <td>NaN</td>
    </tr>
  </tbody>
</table>

</div>




```python
result = df_stacked.unstack().swaplevel(1,0,axis=1).sort_index(axis=1)
result.equals(df_s)
#同样在unstack中可以指定level参数
```




    True



## 三、哑变量与因子化

### 1. Dummy Variable（哑变量）

#### 这里主要介绍get_dummies函数，其功能主要是进行one-hot编码：


```python
df_d = df[['Class','Gender','Weight']]
df_d.head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Class</th>
      <th>Gender</th>
      <th>Weight</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>C_1</td>
      <td>M</td>
      <td>63</td>
    </tr>
    <tr>
      <th>1</th>
      <td>C_1</td>
      <td>NaN</td>
      <td>73</td>
    </tr>
    <tr>
      <th>2</th>
      <td>C_1</td>
      <td>M</td>
      <td>82</td>
    </tr>
    <tr>
      <th>3</th>
      <td>C_1</td>
      <td>F</td>
      <td>81</td>
    </tr>
    <tr>
      <th>4</th>
      <td>C_1</td>
      <td>F</td>
      <td>64</td>
    </tr>
  </tbody>
</table>

</div>



#### 现在希望将上面的表格前两列转化为哑变量，并加入第三列Weight数值：


```python
pd.get_dummies(df_d[['Class','Gender']]).join(df_d['Weight']).head()
#可选prefix参数添加前缀，prefix_sep添加分隔符
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Class_C_1</th>
      <th>Class_C_2</th>
      <th>Class_C_3</th>
      <th>Class_C_4</th>
      <th>Gender_F</th>
      <th>Gender_M</th>
      <th>Weight</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>1</td>
      <td>63</td>
    </tr>
    <tr>
      <th>1</th>
      <td>1</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>73</td>
    </tr>
    <tr>
      <th>2</th>
      <td>1</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>1</td>
      <td>82</td>
    </tr>
    <tr>
      <th>3</th>
      <td>1</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>1</td>
      <td>0</td>
      <td>81</td>
    </tr>
    <tr>
      <th>4</th>
      <td>1</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>1</td>
      <td>0</td>
      <td>64</td>
    </tr>
  </tbody>
</table>

</div>



### 2. factorize方法

#### 该方法主要用于自然数编码，并且缺失值会被记做-1，其中sort参数表示是否排序后赋值


```python
codes, uniques = pd.factorize(['b', None, 'a', 'c', 'b'], sort=True)
display(codes)
display(uniques)
```


    array([ 1, -1,  0,  2,  1], dtype=int64)



    array(['a', 'b', 'c'], dtype=object)


## 四、问题与练习

### 1. 问题

#### 【问题一】 上面提到了许多变形函数，如melt/crosstab/pivot/pivot_table/stack/unstack函数，请总结它们各自的使用特点。

melt：将unstacked状态的数据，压缩成stacked。<br>
crosstab：分组统计，可以将某一指标的不同值统计出来。<br>
pivot:可以把类别和值不同的两列重新划分成新的列，功能较少，还不支持重复的行索引。<br>
pivot_table：比pivot的功能更强大，行、列、值都可以为多级。<br>
stack：将横向索引放到纵向，功能与melt相似。<br>
unstack：stack的逆函数。

#### 【问题二】 变形函数和多级索引是什么关系？哪些变形函数会使得索引维数变化？具体如何变化？

变形函数会导致行列索引的变换，因此会涉及到多级索引。pivot_table函数的行、列、值都可以为多级，它会使得维数变化。

#### 【问题三】 请举出一个除了上文提过的关于哑变量方法的例子。


```python
df_d = df[['Address','Gender','Height']]
df_d.head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Address</th>
      <th>Gender</th>
      <th>Height</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>street_1</td>
      <td>M</td>
      <td>173</td>
    </tr>
    <tr>
      <th>1</th>
      <td>street_2</td>
      <td>NaN</td>
      <td>192</td>
    </tr>
    <tr>
      <th>2</th>
      <td>street_2</td>
      <td>M</td>
      <td>186</td>
    </tr>
    <tr>
      <th>3</th>
      <td>street_2</td>
      <td>F</td>
      <td>167</td>
    </tr>
    <tr>
      <th>4</th>
      <td>street_4</td>
      <td>F</td>
      <td>159</td>
    </tr>
  </tbody>
</table>

</div>




```python
pd.get_dummies(df_d[['Address','Gender']]).join(df_d['Height']).head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Address_street_1</th>
      <th>Address_street_2</th>
      <th>Address_street_4</th>
      <th>Address_street_5</th>
      <th>Address_street_6</th>
      <th>Address_street_7</th>
      <th>Gender_F</th>
      <th>Gender_M</th>
      <th>Height</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>1</td>
      <td>173</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0</td>
      <td>1</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>192</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0</td>
      <td>1</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>1</td>
      <td>186</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0</td>
      <td>1</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>1</td>
      <td>0</td>
      <td>167</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0</td>
      <td>0</td>
      <td>1</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>1</td>
      <td>0</td>
      <td>159</td>
    </tr>
  </tbody>
</table>

</div>



#### 【问题四】 使用完stack后立即使用unstack一定能保证变化结果与原始表完全一致吗？

一致的前提是参数要设置正确。

#### 【问题五】 透视表中涉及了三个函数，请分别使用它们完成相同的目标（任务自定）并比较哪个速度最快。


```python
%timeit df.pivot(index='ID',columns='Gender',values='Height')
%timeit pd.pivot_table(df,index='ID',columns='Gender',values='Height')
%timeit pd.crosstab(index=df['Address'],columns=df['Gender'])
```

    2.33 ms ± 158 µs per loop (mean ± std. dev. of 7 runs, 100 loops each)
    9.76 ms ± 912 µs per loop (mean ± std. dev. of 7 runs, 100 loops each)
    9.54 ms ± 792 µs per loop (mean ± std. dev. of 7 runs, 100 loops each)


pivot最快,crosstab其次，pivot_table最慢。

#### 【问题六】 既然melt起到了stack的功能，为什么再设计stack函数？

stack有两个可以设置的参数，并且还有对应的unstack反函数，其功能比melt更强大。

### 2. 练习

#### 【练习一】 继续使用上一章的药物数据集：


```python
pd.read_csv('D:\Python小组\joyful-pandas-master\data/Drugs.csv').head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>YYYY</th>
      <th>State</th>
      <th>COUNTY</th>
      <th>SubstanceName</th>
      <th>DrugReports</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>2010</td>
      <td>VA</td>
      <td>ACCOMACK</td>
      <td>Propoxyphene</td>
      <td>1</td>
    </tr>
    <tr>
      <th>1</th>
      <td>2010</td>
      <td>OH</td>
      <td>ADAMS</td>
      <td>Morphine</td>
      <td>9</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2010</td>
      <td>PA</td>
      <td>ADAMS</td>
      <td>Methadone</td>
      <td>2</td>
    </tr>
    <tr>
      <th>3</th>
      <td>2010</td>
      <td>VA</td>
      <td>ALEXANDRIA CITY</td>
      <td>Heroin</td>
      <td>5</td>
    </tr>
    <tr>
      <th>4</th>
      <td>2010</td>
      <td>PA</td>
      <td>ALLEGHENY</td>
      <td>Hydromorphone</td>
      <td>5</td>
    </tr>
  </tbody>
</table>

</div>



#### (a) 现在请你将数据表转化成如下形态，每行需要显示每种药物在每个地区的10年至17年的变化情况，且前三列需要排序：


```python
df = pd.read_csv('D:\Python小组\joyful-pandas-master\data/Drugs.csv',index_col=['State','COUNTY']).sort_index()
df.head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th></th>
      <th>YYYY</th>
      <th>SubstanceName</th>
      <th>DrugReports</th>
    </tr>
    <tr>
      <th>State</th>
      <th>COUNTY</th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th rowspan="5" valign="top">KY</th>
      <th>ADAIR</th>
      <td>2010</td>
      <td>Methadone</td>
      <td>1</td>
    </tr>
    <tr>
      <th>ADAIR</th>
      <td>2010</td>
      <td>Hydrocodone</td>
      <td>6</td>
    </tr>
    <tr>
      <th>ADAIR</th>
      <td>2011</td>
      <td>Oxycodone</td>
      <td>4</td>
    </tr>
    <tr>
      <th>ADAIR</th>
      <td>2011</td>
      <td>Buprenorphine</td>
      <td>3</td>
    </tr>
    <tr>
      <th>ADAIR</th>
      <td>2011</td>
      <td>Morphine</td>
      <td>2</td>
    </tr>
  </tbody>
</table>

</div>




```python
result = pd.pivot_table(df,index=['State','COUNTY','SubstanceName']
                 ,columns='YYYY'
                 ,values='DrugReports',fill_value='-').reset_index().rename_axis(columns={'YYYY':''})
result.head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>State</th>
      <th>COUNTY</th>
      <th>SubstanceName</th>
      <th>2010</th>
      <th>2011</th>
      <th>2012</th>
      <th>2013</th>
      <th>2014</th>
      <th>2015</th>
      <th>2016</th>
      <th>2017</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>KY</td>
      <td>ADAIR</td>
      <td>Buprenorphine</td>
      <td>-</td>
      <td>3</td>
      <td>5</td>
      <td>4</td>
      <td>27</td>
      <td>5</td>
      <td>7</td>
      <td>10</td>
    </tr>
    <tr>
      <th>1</th>
      <td>KY</td>
      <td>ADAIR</td>
      <td>Codeine</td>
      <td>-</td>
      <td>-</td>
      <td>1</td>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>1</td>
    </tr>
    <tr>
      <th>2</th>
      <td>KY</td>
      <td>ADAIR</td>
      <td>Fentanyl</td>
      <td>-</td>
      <td>-</td>
      <td>1</td>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>-</td>
    </tr>
    <tr>
      <th>3</th>
      <td>KY</td>
      <td>ADAIR</td>
      <td>Heroin</td>
      <td>-</td>
      <td>-</td>
      <td>1</td>
      <td>2</td>
      <td>-</td>
      <td>1</td>
      <td>-</td>
      <td>2</td>
    </tr>
    <tr>
      <th>4</th>
      <td>KY</td>
      <td>ADAIR</td>
      <td>Hydrocodone</td>
      <td>6</td>
      <td>9</td>
      <td>10</td>
      <td>10</td>
      <td>9</td>
      <td>7</td>
      <td>11</td>
      <td>3</td>
    </tr>
  </tbody>
</table>

</div>



#### (b) 现在请将(a)中的结果恢复到原数据表，并通过equal函数检验初始表与新的结果是否一致（返回True）


```python
result_melted = result.melt(id_vars=result.columns[:3],value_vars=result.columns[-8:]
                ,var_name='YYYY',value_name='DrugReports').query('DrugReports != "-"')
result2 = result_melted.sort_values(by=['State','COUNTY','YYYY'
                                    ,'SubstanceName']).reset_index().drop(columns='index')
#下面其实无关紧要，只是交换两个列再改一下类型（因为‘-’所以type变成object了）
cols = list(result2.columns)
a, b = cols.index('SubstanceName'), cols.index('YYYY')
cols[b], cols[a] = cols[a], cols[b]
result2 = result2[cols].astype({'DrugReports':'int','YYYY':'int'})
result2.head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>State</th>
      <th>COUNTY</th>
      <th>YYYY</th>
      <th>SubstanceName</th>
      <th>DrugReports</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>KY</td>
      <td>ADAIR</td>
      <td>2010</td>
      <td>Hydrocodone</td>
      <td>6</td>
    </tr>
    <tr>
      <th>1</th>
      <td>KY</td>
      <td>ADAIR</td>
      <td>2010</td>
      <td>Methadone</td>
      <td>1</td>
    </tr>
    <tr>
      <th>2</th>
      <td>KY</td>
      <td>ADAIR</td>
      <td>2011</td>
      <td>Buprenorphine</td>
      <td>3</td>
    </tr>
    <tr>
      <th>3</th>
      <td>KY</td>
      <td>ADAIR</td>
      <td>2011</td>
      <td>Hydrocodone</td>
      <td>9</td>
    </tr>
    <tr>
      <th>4</th>
      <td>KY</td>
      <td>ADAIR</td>
      <td>2011</td>
      <td>Morphine</td>
      <td>2</td>
    </tr>
  </tbody>
</table>

</div>




```python
df_tidy = df.reset_index().sort_values(by=result2.columns[:4].tolist()).reset_index().drop(columns='index')
df_tidy.head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>State</th>
      <th>COUNTY</th>
      <th>YYYY</th>
      <th>SubstanceName</th>
      <th>DrugReports</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>KY</td>
      <td>ADAIR</td>
      <td>2010</td>
      <td>Hydrocodone</td>
      <td>6</td>
    </tr>
    <tr>
      <th>1</th>
      <td>KY</td>
      <td>ADAIR</td>
      <td>2010</td>
      <td>Methadone</td>
      <td>1</td>
    </tr>
    <tr>
      <th>2</th>
      <td>KY</td>
      <td>ADAIR</td>
      <td>2011</td>
      <td>Buprenorphine</td>
      <td>3</td>
    </tr>
    <tr>
      <th>3</th>
      <td>KY</td>
      <td>ADAIR</td>
      <td>2011</td>
      <td>Hydrocodone</td>
      <td>9</td>
    </tr>
    <tr>
      <th>4</th>
      <td>KY</td>
      <td>ADAIR</td>
      <td>2011</td>
      <td>Morphine</td>
      <td>2</td>
    </tr>
  </tbody>
</table>

</div>




```python
df_tidy.equals(result2)
```




    False



#### 【练习二】 现有一份关于某地区地震情况的数据集，请解决如下问题：


```python
pd.read_csv('D:\Python小组\joyful-pandas-master\data/Earthquake.csv').head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>日期</th>
      <th>时间</th>
      <th>维度</th>
      <th>经度</th>
      <th>方向</th>
      <th>距离</th>
      <th>深度</th>
      <th>烈度</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>2003.05.20</td>
      <td>12:17:44 AM</td>
      <td>39.04</td>
      <td>40.38</td>
      <td>west</td>
      <td>0.1</td>
      <td>10.0</td>
      <td>0.0</td>
    </tr>
    <tr>
      <th>1</th>
      <td>2007.08.01</td>
      <td>12:03:08 AM</td>
      <td>40.79</td>
      <td>30.09</td>
      <td>west</td>
      <td>0.1</td>
      <td>5.2</td>
      <td>4.0</td>
    </tr>
    <tr>
      <th>2</th>
      <td>1978.05.07</td>
      <td>12:41:37 AM</td>
      <td>38.58</td>
      <td>27.61</td>
      <td>south_west</td>
      <td>0.1</td>
      <td>0.0</td>
      <td>0.0</td>
    </tr>
    <tr>
      <th>3</th>
      <td>1997.03.22</td>
      <td>12:31:45 AM</td>
      <td>39.47</td>
      <td>36.44</td>
      <td>south_west</td>
      <td>0.1</td>
      <td>10.0</td>
      <td>0.0</td>
    </tr>
    <tr>
      <th>4</th>
      <td>2000.04.02</td>
      <td>12:57:38 AM</td>
      <td>40.80</td>
      <td>30.24</td>
      <td>south_west</td>
      <td>0.1</td>
      <td>7.0</td>
      <td>0.0</td>
    </tr>
  </tbody>
</table>

</div>



#### (a) 现在请你将数据表转化成如下形态，将方向列展开，并将距离、深度和烈度三个属性压缩：


```python
df = pd.read_csv('D:\Python小组\joyful-pandas-master\data/Earthquake.csv')
df = df.sort_values(by=df.columns.tolist()[:3]).sort_index(axis=1).reset_index().drop(columns='index')
df.head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>方向</th>
      <th>日期</th>
      <th>时间</th>
      <th>深度</th>
      <th>烈度</th>
      <th>经度</th>
      <th>维度</th>
      <th>距离</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>south_east</td>
      <td>1912.08.09</td>
      <td>12:29:00 AM</td>
      <td>16.0</td>
      <td>6.7</td>
      <td>27.2</td>
      <td>40.6</td>
      <td>4.3</td>
    </tr>
    <tr>
      <th>1</th>
      <td>south_west</td>
      <td>1912.08.10</td>
      <td>12:23:00 AM</td>
      <td>15.0</td>
      <td>6.0</td>
      <td>27.1</td>
      <td>40.6</td>
      <td>2.0</td>
    </tr>
    <tr>
      <th>2</th>
      <td>south_west</td>
      <td>1912.08.10</td>
      <td>12:30:00 AM</td>
      <td>15.0</td>
      <td>5.2</td>
      <td>27.1</td>
      <td>40.6</td>
      <td>2.0</td>
    </tr>
    <tr>
      <th>3</th>
      <td>south_east</td>
      <td>1912.08.11</td>
      <td>12:19:04 AM</td>
      <td>30.0</td>
      <td>4.9</td>
      <td>27.2</td>
      <td>40.6</td>
      <td>4.3</td>
    </tr>
    <tr>
      <th>4</th>
      <td>south_west</td>
      <td>1912.08.11</td>
      <td>12:20:00 AM</td>
      <td>15.0</td>
      <td>4.5</td>
      <td>27.1</td>
      <td>40.6</td>
      <td>2.0</td>
    </tr>
  </tbody>
</table>

</div>




```python
result = pd.pivot_table(df,index=['日期','时间','维度','经度']
            ,columns='方向'
            ,values=['烈度','深度','距离'],fill_value='-').stack(level=0).rename_axis(index={None:'地震参数'})
result.head(6)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th>方向</th>
      <th>east</th>
      <th>north</th>
      <th>north_east</th>
      <th>north_west</th>
      <th>south</th>
      <th>south_east</th>
      <th>south_west</th>
      <th>west</th>
    </tr>
    <tr>
      <th>日期</th>
      <th>时间</th>
      <th>维度</th>
      <th>经度</th>
      <th>地震参数</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th rowspan="3" valign="top">1912.08.09</th>
      <th rowspan="3" valign="top">12:29:00 AM</th>
      <th rowspan="3" valign="top">40.6</th>
      <th rowspan="3" valign="top">27.2</th>
      <th>深度</th>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>16</td>
      <td>-</td>
      <td>-</td>
    </tr>
    <tr>
      <th>烈度</th>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>6.7</td>
      <td>-</td>
      <td>-</td>
    </tr>
    <tr>
      <th>距离</th>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>4.3</td>
      <td>-</td>
      <td>-</td>
    </tr>
    <tr>
      <th rowspan="3" valign="top">1912.08.10</th>
      <th rowspan="3" valign="top">12:23:00 AM</th>
      <th rowspan="3" valign="top">40.6</th>
      <th rowspan="3" valign="top">27.1</th>
      <th>深度</th>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>15</td>
      <td>-</td>
    </tr>
    <tr>
      <th>烈度</th>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>6</td>
      <td>-</td>
    </tr>
    <tr>
      <th>距离</th>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>2</td>
      <td>-</td>
    </tr>
  </tbody>
</table>

</div>



#### (b) 现在请将(a)中的结果恢复到原数据表，并通过equal函数检验初始表与新的结果是否一致（返回True）


```python
df_result = result.unstack().stack(0)[(~(result.unstack().stack(0)=='-')).any(1)].reset_index()
df_result.columns.name=None
df_result = df_result.sort_index(axis=1).astype({'深度':'float64','烈度':'float64','距离':'float64'})
df_result.head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }



</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>方向</th>
      <th>日期</th>
      <th>时间</th>
      <th>深度</th>
      <th>烈度</th>
      <th>经度</th>
      <th>维度</th>
      <th>距离</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>south_east</td>
      <td>1912.08.09</td>
      <td>12:29:00 AM</td>
      <td>16.0</td>
      <td>6.7</td>
      <td>27.2</td>
      <td>40.6</td>
      <td>4.3</td>
    </tr>
    <tr>
      <th>1</th>
      <td>south_west</td>
      <td>1912.08.10</td>
      <td>12:23:00 AM</td>
      <td>15.0</td>
      <td>6.0</td>
      <td>27.1</td>
      <td>40.6</td>
      <td>2.0</td>
    </tr>
    <tr>
      <th>2</th>
      <td>south_west</td>
      <td>1912.08.10</td>
      <td>12:30:00 AM</td>
      <td>15.0</td>
      <td>5.2</td>
      <td>27.1</td>
      <td>40.6</td>
      <td>2.0</td>
    </tr>
    <tr>
      <th>3</th>
      <td>south_east</td>
      <td>1912.08.11</td>
      <td>12:19:04 AM</td>
      <td>30.0</td>
      <td>4.9</td>
      <td>27.2</td>
      <td>40.6</td>
      <td>4.3</td>
    </tr>
    <tr>
      <th>4</th>
      <td>south_west</td>
      <td>1912.08.11</td>
      <td>12:20:00 AM</td>
      <td>15.0</td>
      <td>4.5</td>
      <td>27.1</td>
      <td>40.6</td>
      <td>2.0</td>
    </tr>
  </tbody>
</table>

</div>




```python
df_result.astype({'深度':'float64','烈度':'float64','距离':'float64'},copy=False).dtypes
```




    方向     object
    日期     object
    时间     object
    深度    float64
    烈度    float64
    经度    float64
    维度    float64
    距离    float64
    dtype: object




```python
df.equals(df_result)
```




    True



## 五、总结


```python
感觉这些函数用起来感觉跟套娃似的...最关键的是要理清楚思路，然后有的放矢，一步一步来。问题自己回答的，习题程序看的答案，但是部分还是有点看不懂。
```