#### 二叉搜索树
P5076 【深基16.例7】普通二叉树（简化版）

https://www.luogu.com.cn/problem/P5076

```
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;

struct node
{
	int L, r;
	int value, num, size;
	//value表示该节点的值，
	// num表示该值的个数，
	// size表示该节点以及该节点左右子树的数目和
}t[10005];

int cnt = 1;
void Insert(int x, int root)//插入
{
	if (cnt == 1) {
		node tmp = { 0,0,x,1,1 };
		t[cnt] = tmp;
		cnt++;
	}
	else {
		if (x < t[root].value) {
			if (t[root].L == 0) {
				node tmp = { 0,0,x,1,1 };
				t[cnt] = tmp;
				t[root].L = cnt;
				cnt++;
			}
			else {
				Insert(x, t[root].L);
			}
		}
		if (x == t[root].value) {
			t[root].num++;
		}
		if (x > t[root].value) {
			if (t[root].r == 0) {
				node tmp = { 0,0,x,1,1 };
				t[cnt] = tmp;
				t[root].r = cnt;
				cnt++;
			}
			else {
				Insert(x, t[root].r);
			}
		}
	}
	t[root].size = t[t[root].L].size + t[t[root].r].size + t[root].num;
}

int query1(int x, int root)//查找x的排名
{
	if (root == 0)return 1;
	if (x < t[root].value)return query1(x, t[root].L);
	if (x == t[root].value)return t[t[root].L].size + 1;
	if (x > t[root].value)return query1(x, t[root].r)+ t[root].num+t[t[root].L].size;
}

int query2(int x, int root)//查找排名为x的数字
{
	if (x <= t[t[root].L].size)return query2(x, t[root].L);
	if (x <= t[t[root].L].size + t[root].num)return t[root].value;
	if (x > t[t[root].L].size + t[root].num)return query2(x - (t[t[root].L].size + t[root].num), t[root].r);
}

int main()
{
	int q,op,x;
	cin >> q;
	while (q--)
	{
		cin >> op>>x;
		if (op == 1) {
			cout<<query1(x, 1)<<endl;
		}
		if (op == 2) {
			cout<<query2(x, 1)<<endl;
		}
		if (op == 3) {
			int tmp = query1(x, 1);
			if (tmp - 1 == 0) {
				cout << "−2147483647" << endl;
			}
			else {
				cout << query2(tmp-1, 1) << endl;
			}
		}
		if (op == 4) {
			int tmp = query1(x+1, 1) ; //这里的x+1没有问题，只是有点巧妙
			if (tmp  == cnt) {
				cout << "2147483647" << endl;
			}
			else {
				cout << query2(tmp, 1) << endl;
			}
		}
		if (op == 5) {
			Insert(x, 1);
		}

	}
	return 0;
}
```