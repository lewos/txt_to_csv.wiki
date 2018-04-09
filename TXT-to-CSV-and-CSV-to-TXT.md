## TXT to CSV
### Old text file 

qwertyuioasdfghjkl

qwertyuiopsxdcfvgb

qwsdvbnmkl67890096

### New csv 

![](https://github.com/lewos/txt_to_csv/blob/master/Capture.PNG)


***

# CSV to TXT

-to read the df without changing format (dtype=str)
df = pd.read_csv('new1.csv', sep=';',dtype=str)

-make some change in the df
df['tres']='algo'

-to write the csv without the index (index=False)
pd.DataFrame.to_csv(df,sep=';',path_or_buf='new2.csv',index=False)

![](https://github.com/lewos/txt_to_csv/blob/master/Capture2.PNG)
