## Data import and inspection

[Pandas](http://pandas.pydata.org/) is a popular library for data wrangling, we'll use it to load and inspect a csv file that contains the historical web request and cpu usage of a web server:


```python
import pandas as pd

data = pd.read_csv("data/request_rate_vs_CPU.csv")
```

The head command allows one to quickly see the structure of the loaded data:


```python
data.head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Unnamed: 0</th>
      <th>products/science.html</th>
      <th>products/non-fiction.html</th>
      <th>products/fiction.html</th>
      <th>api/comment</th>
      <th>api/product/get.php</th>
      <th>resources/js/basket.js</th>
      <th>CPU</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>2016-08-21 08:00:00</td>
      <td>134.835762</td>
      <td>22.753042</td>
      <td>35.713667</td>
      <td>37.523528</td>
      <td>51.146578</td>
      <td>25.978119</td>
      <td>37.157171</td>
    </tr>
    <tr>
      <th>1</th>
      <td>2016-08-21 08:05:00</td>
      <td>85.566227</td>
      <td>20.918883</td>
      <td>27.833613</td>
      <td>29.001516</td>
      <td>46.606963</td>
      <td>19.972983</td>
      <td>22.831506</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2016-08-21 08:10:00</td>
      <td>121.476458</td>
      <td>18.470509</td>
      <td>42.939950</td>
      <td>30.845971</td>
      <td>48.326172</td>
      <td>25.550460</td>
      <td>39.923117</td>
    </tr>
    <tr>
      <th>3</th>
      <td>2016-08-21 08:15:00</td>
      <td>106.727355</td>
      <td>19.734051</td>
      <td>28.055008</td>
      <td>40.791409</td>
      <td>45.765364</td>
      <td>25.644494</td>
      <td>41.624054</td>
    </tr>
    <tr>
      <th>4</th>
      <td>2016-08-21 08:20:00</td>
      <td>136.213476</td>
      <td>25.699896</td>
      <td>40.172650</td>
      <td>33.057671</td>
      <td>48.259501</td>
      <td>16.087842</td>
      <td>30.987077</td>
    </tr>
  </tbody>
</table>
</div>



We can select the CPU column and plot the data:


```python
data.plot(figsize=(13,8), y="CPU")
```




    <matplotlib.axes._subplots.AxesSubplot at 0x7f2ca658dd30>




![output_26_1](https://user-images.githubusercontent.com/4298268/49671832-77031180-fa69-11e8-83c2-b330aaf0371f.png)


Now to show the plot we need to import `matplotlib.pyplot` and execute the `show()` function.


```python
plt.show()
```

Next we plot the request rates, leaving out the CPU column  as it has another unit:


```python
data.drop('CPU',1).plot(figsize=(13,8))
plt.show()
```


![output_30_0](https://user-images.githubusercontent.com/4298268/49671834-78ccd500-fa69-11e8-9cca-b521a080d544.png)


Now to continue and start to model the data, we'll work with basic numpy arrays. By doing this we also drop the time-information as shown in the plots above.

We extract the column labels as the request_names for later reference:


```python
request_names = data.drop('CPU',1).columns.values
request_names
```




    array(['Unnamed: 0', 'products/science.html', 'products/non-fiction.html',
           'products/fiction.html', 'api/comment', 'api/product/get.php',
           'resources/js/basket.js'], dtype=object)



We extract the request rates as a 2-dimensional numpy array:


```python
request_rates = data.drop('CPU',1).values
request_rates
```




    array([['2016-08-21 08:00:00', 134.835761848, 22.753042458000003, ...,
            37.5235279984, 51.14657756729999, 25.978119290100004],
           ['2016-08-21 08:05:00', 85.56622711060001, 20.918882819300002,
            ..., 29.0015158868, 46.606963461599996, 19.97298273],
           ['2016-08-21 08:10:00', 121.47645775299999, 18.470508861, ...,
            30.845971137800003, 48.3261721288, 25.550459826500003],
           ...,
           ['2016-08-22 07:45:00', 111.827972924, 20.317726288699998, ...,
            37.0041893625, 48.826049070399996, 20.901687913099998],
           ['2016-08-22 07:50:00', 105.622016181, 22.9262920756, ...,
            31.656464423000003, 43.29062839229999, 18.2027885432],
           ['2016-08-22 07:55:00', 102.789516332, 26.1359873123, ...,
            27.946163755, 41.572344827100004, 16.1644038586]], dtype=object)



and the cpu usage as a one-dimensional numpy array


```python
cpu = data['CPU'].values
cpu
```




    array([37.15717068, 22.83150616, 39.92311674, 41.62405385, 30.98707726,
           29.75520591, 34.86917088, 33.89065473, 28.74578966, 37.32043549,
           30.94574298, 35.29240546, 42.47826894, 38.97174646, 33.72886917,
           33.41458534, 37.99202856, 40.65343495, 31.06935212, 37.43285562,
           36.78977337, 48.82205874, 39.11336916, 33.31467168, 43.16982097,
           40.62573527, 40.63159758, 39.24492392, 34.98744464, 39.42994584,
           41.41854389, 40.37546054, 37.75002881, 49.45016658, 43.4962436 ,
           38.63662933, 42.94616302, 47.62938125, 44.3381278 , 43.05966789,
           47.97190224, 39.18271922, 41.93410109, 54.8301092 , 36.65748726,
           38.94114477, 40.8727752 , 47.97820016, 45.21240076, 48.69302521,
           43.72414489, 58.33081823, 40.70891924, 46.45527932, 52.85327785,
           41.08781924, 44.60626146, 56.46405367, 54.16621118, 46.93198417,
           46.92912072, 46.17364585, 56.19062891, 55.37250917, 50.08158463,
           42.09516417, 47.6157627 , 52.20765062, 45.80608211, 48.03356517,
           52.23227233, 53.06076614, 61.69167451, 52.16684505, 44.79036231,
           49.17262438, 46.96078468, 44.67513403, 44.93493614, 48.77324526,
           59.3755253 , 46.86658221, 52.01143555, 56.07772669, 47.58641441,
           42.98885474, 47.53805176, 48.94759872, 47.36185064, 44.83120005,
           38.40184888, 50.16294469, 43.80693159, 47.33688669, 56.06492158,
           47.37971717, 44.15318927, 48.78890948, 45.87681036, 39.09229147,
           47.33540486, 48.18235356, 44.01663498, 32.34946954, 38.1849074 ,
           39.33320305, 45.09793949, 44.83907307, 46.6284114 , 38.39087243,
           45.80161747, 44.61460129, 34.54523281, 36.45585678, 35.137483  ,
           38.58171231, 43.88882972, 42.33599458, 40.97304141, 42.79608579,
           42.27357349, 41.81597452, 38.31698448, 36.26876526, 41.01596056,
           43.64443292, 35.13289545, 46.84084582, 38.30108777, 37.9096948 ,
           35.36003357, 36.24270741, 33.97063561, 35.70175556, 32.86725087,
           28.76420771, 42.29144599, 29.79827347, 32.40813068, 26.90932597,
           27.99516429, 33.0933912 , 30.57157639, 29.64956506, 31.71756731,
           22.68818727, 22.13126732, 25.00387814, 33.93869964, 29.45533557,
           24.95471611, 32.06878321, 31.12660992, 33.05559076, 30.39920945,
           27.07280357, 19.19135745, 26.32064884, 24.8322489 , 21.93243413,
           19.89862439, 25.26981486, 17.66402582, 25.52175728, 29.16023674,
           28.15614932, 22.73313832, 18.90281328, 23.47666647, 28.17381584,
           20.86698435, 20.66745463, 16.66618547, 21.31221936, 22.04724389,
           21.75970743, 21.43233022, 23.94213389, 13.70653075, 11.10929168,
           18.64381082, 12.00918521, 17.02961584, 14.70358782, 24.29501731,
           23.26924837, 21.99723072, 18.92774487, 13.51508704, 14.12154385,
           13.78238068, 17.65861216, 10.78997843, 17.24535878, 18.98486648,
           14.41838849, 17.9838683 ,  9.60273107, 15.77416008, 15.16925369,
           17.84273179, 16.0906698 , 15.05891579, 12.12276363, 11.49105047,
            7.91087379, 11.05786893, 14.63721553, 14.32732996, 12.9819223 ,
            7.65771377, 12.43137816, 14.24385932, 13.51224067, 12.85041558,
           13.93899504, 17.18000666, 17.44338687,  7.7772921 ,  2.41841319,
           12.02073107, 15.50520331, 10.30152597, 17.12118294,  9.34419932,
           16.53547026, 18.29393199, 11.98455123, 12.05083128, 10.76195781,
           22.93195196,  7.18565269, 11.43475983, 10.13722306, 19.30812149,
           17.19708284, 21.22416282, 18.36110321, 16.403181  , 12.57125083,
            8.32447835, 13.24877544, 10.2746896 , 24.8209383 , 16.52758569,
           15.1439467 , 14.77052925, 20.45676081, 11.6280127 , 17.95609632,
           17.19326179, 18.75316284, 19.29330666, 10.42272809, 14.84756981,
           13.59384443, 14.70869187, 20.01988522,  8.71102232, 19.21685214,
           16.4141537 , 15.18909073, 19.08448525, 21.13802343, 18.12973385,
           15.91948301, 22.29994177, 27.68433517, 21.12350795, 14.35892169,
           26.06855636, 21.26348653, 24.4702604 , 26.09830156, 30.83755953,
           24.22049863, 31.35749664, 35.01002364, 30.18619138, 22.79834594,
           28.5725488 , 31.23796605, 31.38169317, 27.13587879, 28.99872868,
           27.22071848, 32.63289058, 24.9146711 ])



### Useful more function


```python
data.info()
```

    <class 'pandas.core.frame.DataFrame'>
    RangeIndex: 288 entries, 0 to 287
    Data columns (total 8 columns):
    Unnamed: 0                   288 non-null object
    products/science.html        288 non-null float64
    products/non-fiction.html    288 non-null float64
    products/fiction.html        288 non-null float64
    api/comment                  288 non-null float64
    api/product/get.php          288 non-null float64
    resources/js/basket.js       288 non-null float64
    CPU                          288 non-null float64
    dtypes: float64(7), object(1)
    memory usage: 18.1+ KB



```python
data.describe()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>products/science.html</th>
      <th>products/non-fiction.html</th>
      <th>products/fiction.html</th>
      <th>api/comment</th>
      <th>api/product/get.php</th>
      <th>resources/js/basket.js</th>
      <th>CPU</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>count</th>
      <td>288.000000</td>
      <td>288.000000</td>
      <td>288.000000</td>
      <td>288.000000</td>
      <td>288.000000</td>
      <td>288.000000</td>
      <td>288.000000</td>
    </tr>
    <tr>
      <th>mean</th>
      <td>110.071080</td>
      <td>20.283317</td>
      <td>29.887822</td>
      <td>34.986067</td>
      <td>49.897809</td>
      <td>20.461415</td>
      <td>30.658851</td>
    </tr>
    <tr>
      <th>std</th>
      <td>49.475194</td>
      <td>8.798237</td>
      <td>13.031900</td>
      <td>15.810072</td>
      <td>22.737996</td>
      <td>9.473394</td>
      <td>13.582288</td>
    </tr>
    <tr>
      <th>min</th>
      <td>3.673289</td>
      <td>3.882287</td>
      <td>3.741172</td>
      <td>3.578500</td>
      <td>6.746684</td>
      <td>1.481784</td>
      <td>2.418413</td>
    </tr>
    <tr>
      <th>25%</th>
      <td>65.070432</td>
      <td>12.330491</td>
      <td>18.052465</td>
      <td>20.921809</td>
      <td>29.762458</td>
      <td>12.162363</td>
      <td>18.252882</td>
    </tr>
    <tr>
      <th>50%</th>
      <td>111.402055</td>
      <td>20.348472</td>
      <td>30.525016</td>
      <td>36.048484</td>
      <td>49.672443</td>
      <td>19.990805</td>
      <td>30.966410</td>
    </tr>
    <tr>
      <th>75%</th>
      <td>156.446739</td>
      <td>28.010866</td>
      <td>40.586083</td>
      <td>49.551770</td>
      <td>71.395443</td>
      <td>28.940991</td>
      <td>42.302583</td>
    </tr>
    <tr>
      <th>max</th>
      <td>207.131763</td>
      <td>39.766448</td>
      <td>59.960618</td>
      <td>65.876806</td>
      <td>95.810125</td>
      <td>39.205733</td>
      <td>61.691675</td>
    </tr>
  </tbody>
</table>
</div>

