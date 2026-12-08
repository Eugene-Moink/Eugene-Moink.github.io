+++
title = 'abc448_c'
date = '2026-12-08T20:44:59+08:00'
draft = false
tags = ["随笔"]
categories = ["生活"]
+++


### 题目概括

给定 $N$ 个带权值 $A_i$ 的球和 $Q$ 次查询。每次查询给出 $K$ 个互不相同的球编号，要求临时移除这些球后，输出剩余球中权值的最小值，随后将球放回（即各次查询相互独立）。

**核心约束**：$1 \leq K \leq 5$，且所有查询的 $K$ 之和不超过 $4 \times 10^5$。这意味着每次被移除的球数量极少，无需复杂数据结构维护动态最值。


##### 思路：

* 这个题因为`k`的值最大是5
* 那么可以考虑先预处理前`6`个（多一个预留）
* 如果每次查询都暴力遍历全部 $N$ 个球找最小值，单次复杂度为 $O(N)$，总复杂度 $O(NQ)$。在 $N=3\times10^5, Q=2\times10^5$ 的极限数据下，运算量高达 $6\times10^{10}$，远超 1-2 秒时限，必然 TLE。
* 提前预处理可将每次查询从 $O(N)$ 降至 $O(K)$。由于 $K \leq 5$ 且 $\sum K \leq 4\times10^5$，总运算量仅约 $4\times10^5$ 级别，相比暴力的 $6\times10^{10}$ 提速近百万倍，确保在时限内稳定 AC。同时，预处理只做一次 $O(N\log N)$，后续查询均为常数级小范围检查，代码逻辑也更简洁不易出错。

```C++
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
using ull = unsigned long long;
void solve()
{
	int n, q;
	cin >> n >> q;
	vector<pair<int, int>> a;
	for (int i = 0; i < n; i++)
	{
		int x;
		cin >> x;
		a.push_back({x, i});
	}
	sort(a.begin(), a.end());

	vector<pair<int, int>> find;
	for (int i = 0; i < 6; i++)
		find.push_back(a[i]);

	while (q--)
	{
		int m;
		cin >> m;
		vector<int> tmp(m);
		for (int &x : tmp)
			cin >> x;

		for (int i = 0; i < 6; i++)
		{
			bool removed = 0;
			for (int j = 0; j < m; j++)
			{
				if (tmp[j] == find[i].second + 1)
					removed = 1;
			}

			if (!removed)
			{
				cout << find[i].first << '\n';
				break;
			}
		}
	}
}

int main()
{
	ios::sync_with_stdio(false);
	cin.tie(nullptr);

	solve();
	return 0;
}

/*
 *  #   #  ###  ##### #   # #   #
 *  ## ## #   #   #   ##  # #  #
 *  # # # #   #   #   # # # ###
 *  #   # #   #   #   #  ## #  #
 *  #   #  ###  ##### #   # #   #
 */
```

**求解思路**：预处理全局权值排序后的候选列表。对于每次查询，由于最多只移除 5 个球，全局最小值若未被移除则直接为答案；若被移除，则只需在排序列表中向后检查至多 $K+1$ 个候选即可找到未被移除的最小值。单次查询时间复杂度为 $O(K)$ 或 $O(K \log N)$，整体可轻松通过。
