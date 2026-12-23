+++
title = 'ABC151 C - Welcome to AtCoder：只统计已通过题目的罚时'
date = '2026-12-23T19:01:24+08:00'
draft = false
tags = ["题解"]
categories = ["做题"]
+++

### ABC151 C - Welcome to AtCoder 题解

[题目链接](https://atcoder.jp/contests/abc151/tasks/abc151_c?lang=en)

#### 题目分析

有 $N$ 道题和 $M$ 条提交记录。每条记录包含题号和判定结果。需要输出两项：至少提交过一次 AC 的题目数，以及这些已通过题目在首次 AC 之前出现的 WA 总数。

这里的关键口径是：**只有最后通过的题目才产生罚时。** 某题如果一直没有 AC，即使有多次 WA，这些 WA 也不计入最终罚时；某题 AC 之后的 WA 同样不计入。

#### 第一版错在哪里

第一版用集合记录已经 AC 的题目。读到 WA 时，如果这题还没 AC，就立刻把总罚时加一。这个判断能忽略“AC 之后才出现的 WA”，但会把“最终始终没有 AC 的题目”的 WA 也加进去。

例如有 3 道题，提交记录是：1 号题 WA，2 号题 WA，2 号题 AC。最后只有 2 号题通过，所以答案是通过 1 题、罚时 1 次。1 号题虽然 WA 过，但没有 AC，不能贡献罚时。

我用 `wa_count[i]` 单独暂存每题的 WA 数，最后只把已经 AC 的题目对应的 WA 加进总罚时。这样读到 WA 时先记录，等知道这题最终有没有通过后再决定是否计入。

#### 统计方法

- `set<int> accepted`：保存已通过的题号。集合自动去重，所以同一题多次 AC 也只算一道。
- `wa_count[i]`：保存第 `i` 题在通过前的 WA 次数。
- 读到 WA 时，只有这题还没 AC 才增加 `wa_count[i]`；如果已经 AC，就忽略这条记录。
- 所有提交读完后，只对 `accepted` 中的题目累加 `wa_count`。

#### 参考代码

```cpp
void solve()
{
    int n, m;
    cin >> n >> m;

    set<int> accepted;
    vector<int> wa_count(n + 1, 0);

    while (m--)
    {
        int problem;
        string verdict;
        cin >> problem >> verdict;

        if (verdict == "AC")
        {
            accepted.insert(problem);
        }
        else if (verdict == "WA" && accepted.find(problem) == accepted.end())
        {
            wa_count[problem]++;
        }
    }

    int penalty = 0;
    for (int problem : accepted)
    {
        penalty += wa_count[problem];
    }

    cout << accepted.size() << ' ' << penalty << '\n';
}
```

#### 正确性说明

提交记录按发生顺序处理。每道题第一次 AC 之前的 WA 会被暂存在 `wa_count` 中；第一次 AC 之后，这道题会进入 `accepted`，之后的 WA 不再计数。遍历结束后，只累加 `accepted` 里的题目，因此未通过题目的 WA 会被排除，而已通过题目的 AC 前 WA 会被保留。集合去重保证通过题数不会因重复 AC 增加。

所以最终的集合大小正好是通过题数，集合中每题的 `wa_count` 之和正好是题目要求的罚时。

#### 复杂度分析

设提交数为 $M$、题目数为 $N$。每条提交最多进行一次集合查询或插入，复杂度为 $O(\log N)$；最后遍历已通过题目，最多 $O(N)$。总时间复杂度为 $O(M\log N + N)$，空间复杂度为 $O(N)$。

#### 这题记住什么

遇到“只对最终完成的项目统计中间错误”的题目，不要在看到错误时就直接累加到最终答案。先按对象分别记录，再根据对象最终是否完成决定哪些记录有效。

这题我独立完成，用时约 **30 分 10 秒**。提交记录截图显示先 WA、后 AC；修正点不是换算法，而是把罚时从“即时全局累加”改成“按题暂存、最终筛选”。