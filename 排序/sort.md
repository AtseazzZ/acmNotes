### sort
### 普通用法
>int a[n];
>sort(a,a+n);//从小到大   
### 自定义排序  
>bool cmp(string a,string b){
	return a+b>b+a;
}
sort(a,a+n,cmp);
