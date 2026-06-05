```
int ch[50][26],cnt[50],idx=0;

void insert(string s)
{
	int p=0;
	rep(i,0,s.size()-1)
	{
		int j=s[i]-'a';
		if(!ch[p][j])ch[p][j]=++idx;
		p=ch[p][j];
	}
	cnt[p]++;
}

int query(string s)
{
	int p=0;
	rep(i,0,s.size()-1)
	{
		int j=s[i]-'a';
		if(!ch[p][j])return 0;
		p=ch[p][j];
	}
	return cnt[p];
}
```
