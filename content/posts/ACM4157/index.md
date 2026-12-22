+++
title = '琪露诺的 K 维偏序'
date = '2026-12-13T19:33:59+08:00'
draft = false
tags = ["题解"]
categories = ["做题"]
+++

## 题意

[题目链接（牛客小白月赛 125 B）](https://ac.nowcoder.com/acm/contest/125080/B)

给一个长度为 $n$ 的单调不减整数数组 $a_1, a_2, \dots, a_n$，有 $q$ 次询问。

每次询问给出两个整数 $k_i$ 和 $x_i$，需要回答：**能否从数组中取出下标互不相同的 $k_i$ 个元素，使得这 $k_i$ 个元素的值都严格小于 $x_i$。**

能则输出 `Yes`，否则输出 `No`。

**数据范围：** $1 \le n, q \le 10^5$，$1 \le a_1 \le a_2 \le \dots \le a_n \le 10^9$，$1 \le k_i \le n$，$1 \le x_i \le 10^9$。

**输出大小写不敏感**，`Yes`、`yes`、`yEs` 均视为肯定回答。

## 思路

* `严格小于`就直接往**二分**考虑。
* `lower_bound` 返回第一个`≥x` 的迭代器，完美对应 **“分界点”** 的定义。
* **不能使用**`upper_bound`，因为它返回的是第一个`>x`的位置，其索引位置代表的是`≤x`的元素个数，会把等于x的元素也算上。

```C++
void solve()
{
	int n, q;
	cin >> n >> q;
	vector<int> a(n);
	for (int &x : a)
		cin >> x;

	while (q--)
	{
		int k, x;
		cin >> k >> x;
		int cnt = lower_bound(a.begin(), a.end(), x) - a.begin();
		if (cnt >= k)
			cout << "Yes\n";
		else
			cout << "No\n";
	}
}
```
