![alt text](image.png)

```
int ne[N];
char P[N],S[N];
void solve() {
	
	cin>>(S+1)>>(P+1);
	ne[1]=0;
	int Slen = strlen(S+1);
	int Plen = strlen(P+1);
	
	for(int i=2,j=0;i<=Plen;i++)
	{
		while(j&&P[i]!=P[j+1])j=ne[j];
		if(P[i]==P[j+1])j++;
		ne[i]=j;
	}
	for(int i=1,j=0;i<=Slen;i++)
	{
		while(j&&S[i]!=P[j+1])j=ne[j];
		if(S[i]==P[j+1])j++;
		if(j==Plen){
			cout<<i-Plen+1<<endl;       //输出P在S中出现的位置			
		}
	}
	for(int i=1;i<=Plen;i++)cout<<ne[i]<<' ';
	
}
```