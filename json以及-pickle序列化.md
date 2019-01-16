# json以及 pickle序列化

# eval文本转化为字典
> 
```
# 生成一个字典
list1={
    "name":"james.liu",
    "age":"23",
    "salay":"1500"
}
# 把字典转化为字符串，写入到文本中
data=str(list1)
with open("./json.txt" ,"w") as f:
    f.write(data)
    f.close()
"""
通过eval转化文字为字典，读出数据
"""
with open("./json.txt","r") as f:
    data=eval(f.read())
    print(data["name"])
```
## json写入

## json读出
