```
//主要是求节点深度dep[i]
void dfs(ll cur,ll faer,ll sum,ll depth) 
{
	sum+=d[cur];
	ds[cur]=sum;
	dep[cur]=depth;
	for(auto it:g[cur])
	{
		if(it==faer)continue;
		dfs(it,cur,sum,depth+1);
	}
}

//fa[u][i]表示节点u向上跳2^i步的节点。代码是用倍增求
void beizen(ll u,ll faer)
{
	fa[u][0]=faer;
	rep(i,1,19)
	{
		fa[u][i]=fa[fa[u][i-1]][i-1];
	}
	for(auto it:g[u])
	{
		if(it==faer)continue;
		beizen(it,u);
	}
}

//lca
ll lca(ll u,ll v)
{
	if(dep[u]<dep[v])swap(u,v);
	pre(i,19,0)
	{
		if(dep[fa[u][i]]>=dep[v]){
			u=fa[u][i];
		}
	}
	if(u==v)return v;
	pre(i,19,0)
	{
		if(fa[u][i]!=fa[v][i]){
			u=fa[u][i];v=fa[v][i];
		}
	}
	return fa[u][0];
}
```