* 无负权、求一个起点 → Dijkstra
* 有负权、求一个起点 → Bellman-Ford / SPFA
* 求任意两点之间最短路 → Floyd

### Dijkstra
```
        pq.push({0,1});
	while(!pq.empty())
	{
		auto cur=pq.top();pq.pop();
		if(!vis[cur.second]){
			vis[cur.second]=1;
			for(auto it:g[cur.second])
			{
				if(dis[it.first]>dis[cur.second]+it.second){
					dis[it.first]=dis[cur.second]+it.second;
				}
				pq.push({dis[it.first],it.first});
			}
		}
	}
```
1.选距离原点最近且未访问的点
2.标记该点访问过（从队列里拿出来了才标记）
3.通过该点去更新其相连的且未访问点的“距离原点最短距离”