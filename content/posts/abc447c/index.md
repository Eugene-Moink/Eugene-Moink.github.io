+++
title = 'abc447_c做法'
date = '2026-12-08T20:33:58+08:00'
draft = false
tags = ["随笔"]
categories = ["生活"]
+++


## 题目概况

给定两个大写英文字母字符串 $S$ 和 $T$，仅允许对 $S$ 执行“在任意位置插入字符 `A`”或“删除一个字符 `A`”两种操作。要求判断能否将 $S$ 变为 $T$，若能则求出最小操作次数，否则输出 `-1`。


##### 思路：

* 想复杂了
* 以为是对多个字母进行操作
* 实际上只对`A`进行操作；去掉A先看长度是否对等，然后再考虑操作次数，进行增或减的操作即是`abs(sa[i] - ta[i])`

```C++
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
using ull = unsigned long long;
void solve()
{
	string s, t;
	cin >> s >> t;
	string ns = "", nt = "";
	vector<int> sa, ta;
	int cnt_sa = 0, cnt_ta = 0;
	for (char c : s)
	{
		if (c == 'A')
			cnt_sa++;
		if (c != 'A')
		{
			ns += c;
			sa.push_back(cnt_sa);
			cnt_sa = 0;
		}
	}
	sa.push_back(cnt_sa);

	for (char c : t)
	{
		if (c == 'A')
			cnt_ta++;
		if (c != 'A')
		{
			nt += c;
			ta.push_back(cnt_ta);
			cnt_ta = 0;
		}
	}
	ta.push_back(cnt_ta);

	if (ns == nt)
	{
		ll ans = 0;
		for (int i = 0; i < sa.size(); i++)
		{
			ans += abs(sa[i] - ta[i]);
		}
		cout << ans;
	}
	else
		cout << -1;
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


**核心性质**：由于操作仅涉及字符 `A`，非 `A` 字符的内容与相对顺序不可改变。因此，将两串中所有 `A` 去除后得到的“骨架串”必须完全相同，否则无解。
