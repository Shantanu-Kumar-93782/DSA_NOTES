# Sliding Window — The Only Framework You Need

## The Root Cause of Confusion

Every variable-window problem has the same two moves: **expand** `r`, **shrink** `l`. Bugs come from not deciding **when to shrink** and **where to record the answer**.

| Goal | Shrink while window is... | Record answer... |
|---|---|---|
| **Longest** | invalid | after the shrink loop |
| **Shortest** | valid | inside the shrink loop |
| **Count** (at most) | invalid | after the loop: `ans += r - l + 1` |

---

## Can I Even Use It?

You need both:

1. The answer is about a **contiguous** subarray or substring (or becomes one after sorting or reframing).
2. **Monotonicity**: moving `r` right pushes the window one way (e.g. sum only grows), and moving `l` right pushes it back.

> [!CAUTION]
> "Sum equals / at least K" with **negative numbers** breaks monotonicity. Use prefix sums (see Trick 11).

```mermaid
flowchart TD
    A[Contiguous subarray / substring?] -->|No| B[Sort first? Reframe? Else another pattern]
    A -->|Yes| C{Length fixed?}
    C -->|Yes| D[Template 1: Fixed]
    C -->|No| E{Monotonic?}
    E -->|No| F[Prefix sum / deque / enumerate a constraint]
    E -->|Yes| G{Asked for?}
    G -->|Longest| H[Template 2]
    G -->|Shortest| I[Template 3]
    G -->|Count| J[Template 4]
```

### Why is it O(n) with a nested `while`?
`l` only moves forward, at most `n` times **in total**. So it is `n` expansions + `n` shrinks. Say this out loud in the interview.

---

## Template 1: Fixed Size `k`

> **Use when**: "subarray of size k", "every window of length k", "permutation of p inside s".

```java
long maxSum(int[] nums, int k) {          // assumes 1 <= k <= nums.length
    long sum = 0, best = Long.MIN_VALUE;
    for (int r = 0; r < nums.length; r++) {
        sum += nums[r];                   // 1) add entering element
        if (r >= k) sum -= nums[r - k];   // 2) remove leaving element
        if (r >= k - 1) best = Math.max(best, sum);  // 3) window is full
    }
    return best;
}
```

## Template 2: Longest Valid Window

> **Use when**: "longest / maximum length such that at most ...".

```java
int l = 0, best = 0;
for (int r = 0; r < n; r++) {
    add(r);
    while (!valid()) remove(l++);      // restore validity
    best = Math.max(best, r - l + 1);  // window is valid here
}
```

The **empty window must be valid**, otherwise the loop runs past `r`.

## Template 3: Shortest Valid Window

> **Use when**: "smallest / minimum length such that at least ...".

```java
int l = 0, best = Integer.MAX_VALUE;
for (int r = 0; r < n; r++) {
    add(r);
    while (valid()) {
        best = Math.min(best, r - l + 1);  // record BEFORE removing
        remove(l++);
    }
}
return best == Integer.MAX_VALUE ? 0 : best;
```

The **empty window must be invalid** (check edge cases like `target <= 0`).

## Template 4: Counting Subarrays

**At most K**: if `[l, r]` is valid, every subarray ending at `r` and starting in `[l, r]` is valid.

```java
while (!valid()) remove(l++);
count += r - l + 1;
```

**At least K**: shrink while valid. All starts `0 .. l-1` work for this `r`.

```java
while (valid()) remove(l++);
count += l;
```

**Exactly K**: not monotonic on its own, so subtract.

```
exactly(K) = atMost(K) - atMost(K - 1)
```

```java
// LC 992: Subarrays with K Different Integers
int subarraysWithKDistinct(int[] nums, int k) {
    return atMost(nums, k) - atMost(nums, k - 1);
}

int atMost(int[] nums, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    int l = 0, count = 0;
    for (int r = 0; r < nums.length; r++) {
        freq.merge(nums[r], 1, Integer::sum);
        while (freq.size() > k) {
            if (freq.merge(nums[l], -1, Integer::sum) == 0) freq.remove(nums[l]);
            l++;
        }
        count += r - l + 1;
    }
    return count;
}
```

Same skeleton: **LC 930** (sum = goal), **LC 1248** (k odd numbers).

> [!WARNING]
> In LC 930 with `goal = 0`, you call `atMost(-1)`. Return 0 early for negative `k`.

---

## The Window State Toolbox

The template rarely changes. **What you maintain inside the window** does.

| Constraint | State | `valid` check |
|---|---|---|
| Sum / product | `long sum` | compare with target |
| No repeats | last-seen index | jump `l` |
| K distinct | frequency map | `map.size()` |
| At most K zeros / bad items | one counter | `bad <= k` |
| Cover all of `t` | `need[]` + `missing` | `missing == 0` |
| Replace ≤ K to make uniform | `freq[]` + `maxFreq` | `len - maxFreq <= k` |
| Max / min of window | monotonic deque | front of deque |
| Median / k-th | two `TreeSet`s | balance sizes |
| Nearest value | `TreeSet` | `floor` / `ceiling` |
| Bitwise OR / AND | count per bit | rebuild from counts |

---

## Core Problems

### Jump with Last-Seen Index (LC #3)
**Think**: "On a repeat, move `l` directly past the previous copy."

```java
int lengthOfLongestSubstring(String s) {
    int[] last = new int[128];             // stores index + 1
    int l = 0, best = 0;
    for (int r = 0; r < s.length(); r++) {
        char c = s.charAt(r);
        l = Math.max(l, last[c]);          // max: l never moves back
        last[c] = r + 1;
        best = Math.max(best, r - l + 1);
    }
    return best;
}
```

### Need / Missing Counter (LC #76)
**Think**: "Shortest window covering `t`" → Template 3.

```java
String minWindow(String s, String t) {
    int[] need = new int[128];
    for (char c : t.toCharArray()) need[c]++;
    int missing = t.length(), l = 0, start = 0, best = Integer.MAX_VALUE;

    for (int r = 0; r < s.length(); r++) {
        if (need[s.charAt(r)]-- > 0) missing--;       // useful char
        while (missing == 0) {
            if (r - l + 1 < best) { best = r - l + 1; start = l; }
            if (++need[s.charAt(l++)] > 0) missing++;  // lost a required char
        }
    }
    return best == Integer.MAX_VALUE ? "" : s.substring(start, start + best);
}
```

A negative `need[c]` means the window has **surplus** of `c`.

### Anagram / Permutation Match (LC #438, #567)
**Think**: same counter, fixed size.

```java
List<Integer> findAnagrams(String s, String p) {
    int[] need = new int[26];
    for (char c : p.toCharArray()) need[c - 'a']++;
    int k = p.length(), missing = k;
    List<Integer> res = new ArrayList<>();

    for (int r = 0; r < s.length(); r++) {
        if (need[s.charAt(r) - 'a']-- > 0) missing--;
        if (r >= k && ++need[s.charAt(r - k) - 'a'] > 0) missing++;
        if (missing == 0) res.add(r - k + 1);
    }
    return res;
}
```

---

## The Tricks

### Trick 1: Non-Shrinking Window (LC #424)
For **longest** only: you never need a window smaller than your best. Replace `while` with `if`, and let `maxFreq` stay stale. The answer can only improve when `maxFreq` hits a new high.

```java
int characterReplacement(String s, int k) {
    int[] f = new int[26];
    int l = 0, maxF = 0;
    for (int r = 0; r < s.length(); r++) {
        maxF = Math.max(maxF, ++f[s.charAt(r) - 'A']);
        if (r - l + 1 - maxF > k) f[s.charAt(l++) - 'A']--;  // slide, don't shrink
    }
    return s.length() - l;   // final window size = best
}
```

### Trick 2: Reframe the Question

| Problem says | Solve instead |
|---|---|
| Flip at most K zeros (LC 1004) | Longest window with ≤ K zeros |
| Delete one element (LC 1493) | Longest window with ≤ 1 zero, answer `len - 1` |
| Take k from either end (LC 1423) | **Min** sum window of size `n - k` |
| Remove from ends to reduce `x` to 0 (LC 1658) | **Longest** window with sum `total - x` (handle `< 0` and `== 0`) |
| Minimum swaps to group all 1s (LC 1151) | Window of size `ones`, maximise ones inside |
| Change cost within budget (LC 1208) | Longest window with `sum(cost) <= budget` |

### Trick 3: Circular Array (LC #2134)
Loop past the end and index with `% n`.

```java
int minSwaps(int[] a) {
    int n = a.length, ones = 0;
    for (int x : a) ones += x;
    int cur = 0, best = 0;
    for (int i = 0; i < n + ones; i++) {
        cur += a[i % n];
        if (i >= ones) cur -= a[(i - ones) % n];
        best = Math.max(best, cur);
    }
    return ones - best;
}
```

### Trick 4: Sort First, Then Window (LC #1838)
**Think**: order doesn't matter, so the best group is contiguous after sorting. Cost to raise all to `a[r]` is `a[r] * len - sum`.

```java
int maxFrequency(int[] a, int k) {
    Arrays.sort(a);
    long sum = 0;
    int l = 0, best = 0;
    for (int r = 0; r < a.length; r++) {
        sum += a[r];
        while ((long) a[r] * (r - l + 1) - sum > k) sum -= a[l++];
        best = Math.max(best, r - l + 1);
    }
    return best;
}
```

Also **LC 2009**: sort, dedupe, find the longest window with `a[r] - a[l] <= n - 1`.

### Trick 5: Enumerate a Constraint to Force Monotonicity (LC #395)
"Every char appears at least k times" is not monotonic. Fix the number of distinct chars (1..26) and it becomes monotonic.

```java
int longestSubstring(String s, int k) {
    int best = 0;
    for (int target = 1; target <= 26; target++) {
        int[] f = new int[26];
        int l = 0, distinct = 0, ok = 0;   // ok = chars with freq >= k
        for (int r = 0; r < s.length(); r++) {
            int c = s.charAt(r) - 'a';
            if (f[c] == 0) distinct++;
            if (++f[c] == k) ok++;
            while (distinct > target) {
                int d = s.charAt(l++) - 'a';
                if (f[d] == k) ok--;
                if (--f[d] == 0) distinct--;
            }
            if (distinct == ok) best = Math.max(best, r - l + 1);
        }
    }
    return best;
}
```

### Trick 6: Track Last Positions (LC #1358, #2444)
For counting, sometimes no `l` pointer is needed.

```java
// LC 1358: substrings containing a, b and c
int numberOfSubstrings(String s) {
    int[] last = {-1, -1, -1};
    int ans = 0;
    for (int r = 0; r < s.length(); r++) {
        last[s.charAt(r) - 'a'] = r;
        ans += 1 + Math.min(last[0], Math.min(last[1], last[2]));
    }
    return ans;
}

// LC 2444: subarrays with min == minK and max == maxK
long countSubarrays(int[] nums, int minK, int maxK) {
    long ans = 0;
    int bad = -1, lo = -1, hi = -1;
    for (int i = 0; i < nums.length; i++) {
        if (nums[i] < minK || nums[i] > maxK) bad = i;
        if (nums[i] == minK) lo = i;
        if (nums[i] == maxK) hi = i;
        ans += Math.max(0, Math.min(lo, hi) - bad);
    }
    return ans;
}
```

### Trick 7: Monotonic Deque (LC #239, #1438)
Store **indices**. Before adding, pop from the back everything the new element beats. Pop from the front when it leaves the window.

```java
int[] maxSlidingWindow(int[] nums, int k) {
    Deque<Integer> dq = new ArrayDeque<>();    // values decreasing
    int[] res = new int[nums.length - k + 1];
    for (int r = 0; r < nums.length; r++) {
        while (!dq.isEmpty() && nums[dq.peekLast()] <= nums[r]) dq.pollLast();
        dq.addLast(r);
        if (dq.peekFirst() <= r - k) dq.pollFirst();
        if (r >= k - 1) res[r - k + 1] = nums[dq.peekFirst()];
    }
    return res;
}
```

Variable window needing both max and min → **two deques**:

```java
// LC 1438: longest subarray with max - min <= limit
int longestSubarray(int[] nums, int limit) {
    Deque<Integer> mx = new ArrayDeque<>(), mn = new ArrayDeque<>();
    int l = 0, best = 0;
    for (int r = 0; r < nums.length; r++) {
        while (!mx.isEmpty() && nums[mx.peekLast()] <= nums[r]) mx.pollLast();
        while (!mn.isEmpty() && nums[mn.peekLast()] >= nums[r]) mn.pollLast();
        mx.addLast(r);
        mn.addLast(r);
        while (nums[mx.peekFirst()] - nums[mn.peekFirst()] > limit) {
            if (mx.peekFirst() == l) mx.pollFirst();
            if (mn.peekFirst() == l) mn.pollFirst();
            l++;
        }
        best = Math.max(best, r - l + 1);
    }
    return best;
}
```

### Trick 8: Two Ordered Sets for Median (LC #480)
`PriorityQueue.remove` is O(k). `TreeSet` of indices gives O(log k).

```java
double[] medianSlidingWindow(int[] a, int k) {
    Comparator<Integer> cmp = (i, j) ->
        a[i] != a[j] ? Integer.compare(a[i], a[j]) : Integer.compare(i, j);  // tie-break!
    TreeSet<Integer> lo = new TreeSet<>(cmp), hi = new TreeSet<>(cmp);
    double[] res = new double[a.length - k + 1];

    for (int r = 0; r < a.length; r++) {
        if (r >= k && !lo.remove(r - k)) hi.remove(r - k);
        lo.add(r);
        hi.add(lo.pollLast());
        if (hi.size() > lo.size()) lo.add(hi.pollFirst());
        if (r >= k - 1)
            res[r - k + 1] = k % 2 == 1 ? a[lo.last()]
                           : ((double) a[lo.last()] + a[hi.first()]) / 2;
    }
    return res;
}
```

**LC 220** (values within `t`, indices within `k`):

```java
boolean containsNearbyAlmostDuplicate(int[] nums, int k, int t) {
    TreeSet<Long> set = new TreeSet<>();
    for (int i = 0; i < nums.length; i++) {
        Long x = set.ceiling((long) nums[i] - t);
        if (x != null && x <= (long) nums[i] + t) return true;
        set.add((long) nums[i]);
        if (i >= k) set.remove((long) nums[i - k]);
    }
    return false;
}
```

### Trick 9: Word-Sized Steps (LC #30)
Run one window per starting offset `0 .. w-1`, moving a whole word at a time.

```java
List<Integer> findSubstring(String s, String[] words) {
    int w = words[0].length(), m = words.length;
    Map<String, Integer> need = new HashMap<>();
    for (String x : words) need.merge(x, 1, Integer::sum);
    List<Integer> res = new ArrayList<>();

    for (int off = 0; off < w; off++) {
        Map<String, Integer> have = new HashMap<>();
        int l = off, cnt = 0;
        for (int r = off; r + w <= s.length(); r += w) {
            String x = s.substring(r, r + w);
            if (!need.containsKey(x)) { have.clear(); cnt = 0; l = r + w; continue; }
            have.merge(x, 1, Integer::sum);
            cnt++;
            while (have.get(x) > need.get(x)) {
                have.merge(s.substring(l, l + w), -1, Integer::sum);
                l += w;
                cnt--;
            }
            if (cnt == m) res.add(l);
        }
    }
    return res;
}
```

### Trick 10: Merge, Then Window (LC #632)
Smallest range covering K lists: put all `(value, listId)` pairs in one array, sort by value, then find the minimum window containing all K ids (Template 3, like LC 76). Minimise `value[r] - value[l]`, not the length.

### Trick 11: When Negatives Break the Window

**Exact sum → prefix sum + HashMap (LC #560)**

```java
int subarraySum(int[] nums, int k) {
    Map<Integer, Integer> seen = new HashMap<>();
    seen.put(0, 1);
    int sum = 0, count = 0;
    for (int x : nums) {
        sum += x;
        count += seen.getOrDefault(sum - k, 0);
        seen.merge(sum, 1, Integer::sum);
    }
    return count;
}
```

**Shortest with sum ≥ K → prefix sum + deque (LC #862)**

```java
int shortestSubarray(int[] nums, int k) {
    int n = nums.length, best = n + 1;
    long[] p = new long[n + 1];
    for (int i = 0; i < n; i++) p[i + 1] = p[i] + nums[i];

    Deque<Integer> dq = new ArrayDeque<>();     // prefix values increasing
    for (int r = 0; r <= n; r++) {
        while (!dq.isEmpty() && p[r] - p[dq.peekFirst()] >= k)
            best = Math.min(best, r - dq.pollFirst());
        while (!dq.isEmpty() && p[dq.peekLast()] >= p[r]) dq.pollLast();
        dq.addLast(r);
    }
    return best <= n ? best : -1;
}
```

Related: **LC 325** (longest with sum k), **LC 974** (divisible by k), **LC 53** (max sum → Kadane).

### Trick 12: DP Over a Window (LC #1696, #1425)
`dp[i] = nums[i] + max(dp[i-k .. i-1])` → keep that max in a deque: O(nk) becomes O(n).

```java
int maxResult(int[] nums, int k) {
    int n = nums.length;
    int[] dp = new int[n];
    dp[0] = nums[0];
    Deque<Integer> dq = new ArrayDeque<>();
    dq.add(0);
    for (int i = 1; i < n; i++) {
        if (dq.peekFirst() < i - k) dq.pollFirst();
        dp[i] = nums[i] + dp[dq.peekFirst()];
        while (!dq.isEmpty() && dp[dq.peekLast()] <= dp[i]) dq.pollLast();
        dq.addLast(i);
    }
    return dp[n - 1];
}
```

**LC 1499** uses the same idea: maximise `(y_i - x_i)` over the points within distance `k`.

### Trick 13: Binary Search on Length + Fixed Window (LC #1044)
If a duplicate of length `L` exists, one of every smaller length exists too. That is "find the **last** true" → your Binary Search Variant B (ceiling mid).

```java
String longestDupSubstring(String s) {
    int lo = 0, hi = s.length() - 1;
    while (lo < hi) {
        int mid = lo + (hi - lo + 1) / 2;
        if (duplicate(s, mid) >= 0) lo = mid;
        else hi = mid - 1;
    }
    if (lo == 0) return "";
    int start = duplicate(s, lo);
    return s.substring(start, start + lo);
}

// Rolling hash (Rabin-Karp): start of a repeated substring of this length, or -1
int duplicate(String s, int len) {
    final long B = 131, M = 1_000_000_007L;
    long top = 1, h = 0;
    for (int i = 1; i < len; i++) top = top * B % M;
    Map<Long, List<Integer>> seen = new HashMap<>();
    for (int r = 0; r < s.length(); r++) {
        if (r >= len) h = (h - s.charAt(r - len) * top % M + M) % M;
        h = (h * B + s.charAt(r)) % M;
        if (r >= len - 1) {
            int start = r - len + 1;
            List<Integer> bucket = seen.computeIfAbsent(h, x -> new ArrayList<>());
            for (int j : bucket)
                if (s.regionMatches(j, s, start, len)) return start;  // verify collision
            bucket.add(start);
        }
    }
    return -1;
}
```

### Trick 14: Bitwise Windows

Only four operations are needed:

| Code | Meaning |
|---|---|
| `a & b` | bits set in **both** (`0110 & 0011 = 0010`) |
| `a \| b` | bits set in **either** (`0110 \| 0011 = 0111`) |
| `a ^ b` | bits set in **exactly one**; removes `b` from `a` if `a` already contains all of `b` |
| `(x >> i) & 1` | the i-th bit of `x`, counting from 0 on the right |

**No two elements share a bit (LC #2401)**

```java
int longestNiceSubarray(int[] a) {
    int used = 0, l = 0, best = 0;
    for (int r = 0; r < a.length; r++) {
        while ((used & a[r]) != 0) used ^= a[l++];  // remove from the left
        used |= a[r];
        best = Math.max(best, r - l + 1);
    }
    return best;
}
```

**Shortest subarray with OR ≥ K (LC #3097)**: OR can't be "undone", so count how many elements have each bit.

```java
int minimumSubarrayLength(int[] nums, int k) {
    int[] cnt = new int[31];
    int l = 0, or = 0, best = Integer.MAX_VALUE;
    for (int r = 0; r < nums.length; r++) {
        or |= nums[r];
        for (int b = 0; b < 31; b++) cnt[b] += (nums[r] >> b) & 1;

        while (l <= r && or >= k) {
            best = Math.min(best, r - l + 1);
            or = 0;
            for (int b = 0; b < 31; b++) {
                cnt[b] -= (nums[l] >> b) & 1;
                if (cnt[b] > 0) or |= 1 << b;   // 1 << b = only bit b set
            }
            l++;
        }
    }
    return best == Integer.MAX_VALUE ? -1 : best;
}
```

---

## Bugs That Cost Offers

| Bug | Fix |
|---|---|
| `if` instead of `while` when shrinking | `while`, except the non-shrinking trick |
| Map keeps zero counts, so `size()` is wrong | `remove` the key at 0 |
| `int` overflow in sum / count | `long` (count can reach n(n+1)/2) |
| `l` moves backwards on last-seen jump | `l = Math.max(l, last[c])` |
| Comparing `Integer` values with `==` | `.equals()` or `.intValue()` |
| `TreeSet` drops equal values | tie-break by index |
| LC 713 with `k <= 1` | return 0 early |
| Deque stores values, can't expire them | store indices |

---

## In the Interview

1. **Brute force** in one line, with its complexity.
2. **Justify the window**: "Adding elements only increases X, so once invalid it stays invalid until I move `l`."
3. **Name state and validity** before coding.
4. **Dry run** a small input, including when `l` moves.
5. **Edge cases**: empty input, `k = 0`, `k > n`, duplicates, negatives.
6. **Complexity**: time is amortised O(n); state the space used by the map or deque.

Be ready for follow-ups: *What if there are negatives? What if it's a stream? What if the alphabet is Unicode? Can you do one pass?*

---

## Practice Ladder

Solve without looking. If you needed a hint, redo it after 2 weeks.

**Level 1: Templates**
- [ ] 643 Maximum Average Subarray I
- [ ] 1456 Max Vowels in a Substring of Given Length
- [ ] 219 Contains Duplicate II
- [ ] 3 Longest Substring Without Repeating Characters
- [ ] 209 Minimum Size Subarray Sum
- [ ] 1004 Max Consecutive Ones III

**Level 2: State and reframing**
- [ ] 904 Fruit Into Baskets
- [ ] 567 Permutation in String
- [ ] 438 Find All Anagrams
- [ ] 424 Longest Repeating Character Replacement
- [ ] 1423 Maximum Points from Cards
- [ ] 1658 Minimum Operations to Reduce X to Zero
- [ ] 2134 Minimum Swaps to Group All 1's II

**Level 3: Counting**
- [ ] 713 Subarray Product Less Than K
- [ ] 930 Binary Subarrays With Sum
- [ ] 1248 Count Number of Nice Subarrays
- [ ] 1358 Substrings Containing All Three Characters
- [ ] 2962 Subarrays Where Max Appears at Least K Times
- [ ] 2302 Count Subarrays With Score Less Than K

**Level 4: Hard**
- [ ] 76 Minimum Window Substring
- [ ] 239 Sliding Window Maximum
- [ ] 992 Subarrays with K Different Integers
- [ ] 1438 Longest Subarray With Absolute Diff ≤ Limit
- [ ] 1838 Frequency of the Most Frequent Element
- [ ] 2444 Count Subarrays With Fixed Bounds
- [ ] 30 Substring with Concatenation of All Words
- [ ] 632 Smallest Range Covering K Lists
- [ ] 862 Shortest Subarray with Sum at Least K
- [ ] 480 Sliding Window Median

---

## TL;DR — The 5 Rules

1. **Check monotonicity first.** No monotonicity, no window.
2. **Longest** → shrink while invalid, record after.
3. **Shortest** → shrink while valid, record inside.
4. **Count** → `ans += r - l + 1`, and `exactly(K) = atMost(K) - atMost(K-1)`.
5. **Window max/min** → monotonic deque of indices.
