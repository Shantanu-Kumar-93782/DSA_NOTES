# Sorting Algorithms: Revision Notes (Java)

Five algorithms, one page each: idea, template, complexity, trigger phrases, pitfalls, linked problems. Revise by covering the code and rewriting it from memory.

## Quick comparison

| Algorithm | Best | Average | Worst | Space | Stable | In-place |
| --- | --- | --- | --- | --- | --- | --- |
| Merge sort | n log n | n log n | n log n | O(n) | Yes | No |
| Quick sort | n log n | n log n | n² | O(log n) stack | No | Yes |
| Heap sort | n log n | n log n | n log n | O(1) | No | Yes |
| Counting sort | n + k | n + k | n + k | O(n + k) | Yes (prefix-sum version) | No |
| Radix sort (LSD) | d(n + b) | d(n + b) | d(n + b) | O(n + b) | Yes | No |
| Insertion sort | n | n² | n² | O(1) | Yes | Yes |

Comparison sorts cannot beat O(n log n) in the worst case (decision tree lower bound: n! outcomes need at least log₂(n!) comparisons). Non-comparison sorts get past it by using the structure of the keys.

## 1. Merge sort

**Core idea.** Split the array in half, sort each half recursively, then merge the two sorted halves with two pointers.

**Template (half-open range `[lo, hi)`).**

```java
void mergeSort(int[] a, int lo, int hi) {
    if (hi - lo <= 1) return;
    int mid = lo + (hi - lo) / 2;
    mergeSort(a, lo, mid);
    mergeSort(a, mid, hi);
    merge(a, lo, mid, hi);
}

void merge(int[] a, int lo, int mid, int hi) {
    int[] tmp = new int[hi - lo];
    int i = lo, j = mid, k = 0;
    while (i < mid && j < hi) tmp[k++] = a[i] <= a[j] ? a[i++] : a[j++];
    while (i < mid) tmp[k++] = a[i++];
    while (j < hi)  tmp[k++] = a[j++];
    System.arraycopy(tmp, 0, a, lo, tmp.length);
}
```

**Variant: count inversions (pairs i < j with a\[i\] > a\[j\]).** Only the merge loop changes. When the right element goes first, every remaining element in the left half forms an inversion with it.

```java
while (i < mid && j < hi) {
    if (a[i] <= a[j]) tmp[k++] = a[i++];
    else { count += mid - i; tmp[k++] = a[j++]; }
}
```

**Variant: sort a linked list.** Find the middle with slow/fast pointers, cut the list there, sort both halves recursively, merge with a dummy node. Space is O(log n) for the recursion stack, and no extra array is needed.

**Trigger phrases.**

- “Count pairs (i < j) such that ...” (inversions, reverse pairs, smaller numbers after self)
- “Sort a linked list in O(n log n)”
- “Stable sort is required”
- “Data too big for memory” (external merge sort)
- “Merge k sorted ...” (merge idea, heap for efficiency)

**Pitfalls.**

- `mid = (lo + hi) / 2` can overflow. Use `lo + (hi - lo) / 2`.
- Use `<=` in the comparison to keep the sort stable.
- Forgetting to copy the temp array back.
- In counting problems, the count must be taken before elements are moved, and when you need indices (smaller numbers after self), sort an array of indices instead of values.

**Linked problems.** Sort List, Count of Smaller Numbers After Self, Reverse Pairs, Count of Range Sum, Merge Two Sorted Lists.

## 2. Quick sort and quickselect

**Core idea.** Pick a pivot, partition so everything smaller is on the left and everything larger is on the right, which puts the pivot in its final position. Recurse on both sides. Quickselect recurses only on the side that contains the target index.

**Template (inclusive range `[lo, hi]`, Lomuto partition, random pivot).**

```java
void quickSort(int[] a, int lo, int hi) {
    if (lo >= hi) return;
    int p = partition(a, lo, hi);
    quickSort(a, lo, p - 1);
    quickSort(a, p + 1, hi);
}

int partition(int[] a, int lo, int hi) {
    int r = lo + ThreadLocalRandom.current().nextInt(hi - lo + 1);
    swap(a, r, hi);                 // move random pivot to the end
    int pivot = a[hi], i = lo;      // i = next slot for an element < pivot
    for (int j = lo; j < hi; j++) {
        if (a[j] < pivot) swap(a, i++, j);
    }
    swap(a, i, hi);                 // pivot into its final place
    return i;
}

void swap(int[] a, int i, int j) { int t = a[i]; a[i] = a[j]; a[j] = t; }
```

**Quickselect: kth smallest (0-indexed `k`).** For the kth largest, use `k = n - kth`.

```java
int quickSelect(int[] a, int k) {
    int lo = 0, hi = a.length - 1;
    while (lo <= hi) {
        int p = partition(a, lo, hi);
        if (p == k) return a[p];
        if (p < k) lo = p + 1; else hi = p - 1;
    }
    return -1;
}
```

**Variant: Dutch National Flag (three-way partition).** Handles many duplicates and Sort Colors in one pass.

```java
int lo = 0, mid = 0, hi = a.length - 1;
while (mid <= hi) {
    if (a[mid] == 0)      swap(a, lo++, mid++);
    else if (a[mid] == 2) swap(a, mid, hi--);   // do not advance mid here
    else                  mid++;
}
```

**Trigger phrases.**

- “kth largest / smallest, O(n) average” (quickselect)
- “Sort an array of 0s, 1s, 2s” or “partition around a value” (three-way partition)
- “Move zeroes / segregate elements in place” (partition idea)
- “Median of an unsorted array”

**Pitfalls.**

- Worst case O(n²) on sorted input with a fixed pivot. Randomize the pivot.
- Lomuto degrades to O(n²) when all elements are equal. Use three-way partition for heavy duplicates.
- In Dutch flag, after swapping with `hi` do not advance `mid`, because the swapped-in element is unchecked.
- Mixing up inclusive and half-open bounds between partition and the recursion.
- Not stable.

**Linked problems.** Kth Largest Element in an Array, Sort Colors, Top K Frequent Elements (quickselect variant), K Closest Points to Origin, Wiggle Sort II.

## 3. Heap sort and heap (priority queue) patterns

**Core idea.** A binary heap keeps the max (or min) at the root in O(1), with O(log n) insert and remove. Heap sort builds a max-heap, then repeatedly swaps the root to the end and shrinks the heap. In interviews, the heap patterns matter far more than heap sort itself.

**Heap sort template (array-based max-heap).**

```java
void heapSort(int[] a) {
    int n = a.length;
    for (int i = n / 2 - 1; i >= 0; i--) siftDown(a, i, n);   // build heap in O(n)
    for (int end = n - 1; end > 0; end--) {
        swap(a, 0, end);
        siftDown(a, 0, end);
    }
}

void siftDown(int[] a, int i, int n) {
    while (true) {
        int l = 2 * i + 1, r = l + 1, big = i;
        if (l < n && a[l] > a[big]) big = l;
        if (r < n && a[r] > a[big]) big = r;
        if (big == i) return;
        swap(a, i, big);
        i = big;
    }
}
```

Index rules (0-based): parent `(i - 1) / 2`, children `2i + 1` and `2i + 2`.

**Pattern A: top k largest.** Keep a **min-heap of size k**. Add each element and pop when size exceeds k. The root is the kth largest. Time O(n log k).

```java
PriorityQueue<Integer> pq = new PriorityQueue<>();
for (int x : nums) {
    pq.offer(x);
    if (pq.size() > k) pq.poll();
}
return pq.peek();
```

**Pattern B: merge k sorted lists.** Push the head of each list into a min-heap keyed by value. Pop the smallest, append it, push its successor. Time O(N log k).

**Pattern C: running median with two heaps.** A max-heap holds the lower half and a min-heap holds the upper half. Keep their sizes equal or off by one (lower half may have one extra).

```java
PriorityQueue<Integer> lo = new PriorityQueue<>(Collections.reverseOrder());
PriorityQueue<Integer> hi = new PriorityQueue<>();

void add(int x) {
    lo.offer(x);
    hi.offer(lo.poll());
    if (hi.size() > lo.size()) lo.offer(hi.poll());
}
double median() {
    return lo.size() > hi.size() ? lo.peek() : (lo.peek() + hi.peek()) / 2.0;
}
```

**Pattern D: scheduling by earliest end.** Sort by start time, keep a min-heap of end times. Used for Meeting Rooms II and similar problems.

**Trigger phrases.**

- “Top k”, “kth largest in a stream”, “k most frequent”
- “Merge k sorted”
- “Median of a data stream”
- “Minimum number of rooms / machines”, “always process the smallest/earliest next”

**Pitfalls.**

- Min-heap for top-k **largest**, max-heap for top-k **smallest**. It feels backwards, so remember it explicitly.
- Java comparators: never write `(a, b) -> a - b`, because it can overflow. Use `Integer.compare(a, b)`.
- `PriorityQueue.remove(Object)` is O(n). Use lazy deletion if you need removals.
- `PriorityQueue` iteration order is not sorted.
- Heap sort is not stable and has poor cache behavior, which is why it is rarely used in practice.

**Linked problems.** Kth Largest Element in a Stream, Merge k Sorted Lists, Find Median from Data Stream, Task Scheduler, Meeting Rooms II, K Closest Points to Origin.

## 4. Counting sort, bucket sort, radix sort

**Core idea.** Sort without comparing elements, by using the key values directly. Counting sort tallies occurrences per value. Bucket sort distributes elements into ranges or categories. Radix sort applies a stable counting sort digit by digit, from least significant to most significant. They apply when the key range is small or bounded.

**Counting sort template (stable, values in `[0, max]`).**

```java
int[] countingSort(int[] a, int max) {
    int[] cnt = new int[max + 2];
    for (int x : a) cnt[x + 1]++;                       // cnt[v+1] = occurrences of v
    for (int i = 0; i <= max; i++) cnt[i + 1] += cnt[i];  // cnt[v] = start index of v
    int[] out = new int[a.length];
    for (int x : a) out[cnt[x]++] = x;                  // forward pass keeps it stable
    return out;
}
```

**Bucket by frequency (Top K Frequent Elements).** Buckets are indexed by frequency from 1 to n. Walk from the highest frequency downward and collect k elements. Time O(n).

```java
Map<Integer, Integer> freq = new HashMap<>();
for (int x : nums) freq.merge(x, 1, Integer::sum);

List<Integer>[] buckets = new List[nums.length + 1];
for (var e : freq.entrySet()) {
    int f = e.getValue();
    if (buckets[f] == null) buckets[f] = new ArrayList<>();
    buckets[f].add(e.getKey());
}
int[] res = new int[k];
int idx = 0;
for (int f = buckets.length - 1; f >= 0 && idx < k; f--) {
    if (buckets[f] == null) continue;
    for (int x : buckets[f]) { if (idx < k) res[idx++] = x; }
}
```

**Radix sort (LSD, non-negative ints, base 10).**

```java
void radixSort(int[] a) {
    int max = Arrays.stream(a).max().getAsInt();
    int[] out = new int[a.length];
    for (long exp = 1; max / exp > 0; exp *= 10) {
        int[] cnt = new int[10];
        for (int x : a) cnt[(int) ((x / exp) % 10)]++;
        for (int d = 1; d < 10; d++) cnt[d] += cnt[d - 1];
        for (int i = a.length - 1; i >= 0; i--) {          // backward pass keeps it stable
            int d = (int) ((a[i] / exp) % 10);
            out[--cnt[d]] = a[i];
        }
        System.arraycopy(out, 0, a, 0, a.length);
    }
}
```

**Trigger phrases.**

- “Values are in a small range” or “only k distinct values” (counting sort)
- “Sort by frequency”, “top k frequent” (bucket by count)
- “Maximum gap in O(n)” (bucket with pigeonhole argument)
- “Sort characters / anagram grouping” (26-slot count array)
- “h-index” (counting array capped at n)
- “Sort 32-bit integers in linear time” (radix)

**Pitfalls.**

- Counting sort is only worth it when k is O(n). A huge range wastes memory.
- Negative numbers need an offset (subtract the minimum).
- Radix needs a **stable** inner sort, otherwise earlier digits get scrambled.
- Radix: use `long` for `exp` to avoid overflow near `Integer.MAX_VALUE`.
- Bucket sort’s O(n) average assumes a roughly uniform distribution.

**Linked problems.** Sort Colors (counting approach), Top K Frequent Elements, Maximum Gap, H-Index, Group Anagrams, Sort Characters By Frequency.

## 5. Insertion sort (and what real libraries do)

**Core idea.** Grow a sorted prefix. For each new element, shift larger elements right and drop it into place. Like sorting playing cards in your hand.

**Template.**

```java
void insertionSort(int[] a) {
    for (int i = 1; i < a.length; i++) {
        int key = a[i], j = i - 1;
        while (j >= 0 && a[j] > key) {
            a[j + 1] = a[j];
            j--;
        }
        a[j + 1] = key;
    }
}
```

**Why it matters.**

- O(n) on already or nearly sorted input, O(n²) otherwise, stable, in-place, tiny constant factor.
- Hybrid sorts use it for small subarrays: Timsort finds natural runs, extends short ones with insertion sort, then merges runs. Introsort-style and dual-pivot quicksort implementations also fall back to it for tiny ranges.
- “Online” behavior: it can sort elements as they arrive.

**Java facts worth knowing.**

- `Arrays.sort(Object[])`, `Collections.sort`, `List.sort`: Timsort (stable, O(n log n) worst case, O(n) on nearly sorted input).
- `Arrays.sort(int[])` and other primitive arrays: dual-pivot quicksort (not stable, which doesn’t matter for primitives).
- Python’s `sorted` and `list.sort` also use Timsort.

**Trigger phrases.**

- “Array is nearly sorted” or “each element is at most k positions away” (insertion sort, or a heap of size k + 1)
- “Why does the standard library do X?” (hybrid sorts, stability)
- “Insert into a sorted structure”

**Pitfalls.**

- Using `>` not `>=` in the shift loop. `>=` breaks stability.
- For linked lists, the shifting becomes pointer relinking. Watch for losing the next pointer.

**Linked problems.** Insertion Sort List, Sort an Array (compare approaches), Sort Characters By Frequency (discussion).

## Concepts to be able to explain in one minute

- **Stability:** equal keys keep their original relative order. It matters when sorting by multiple keys (sort by name, then stable sort by age).
- **In-place vs extra space:** merge sort needs O(n) for arrays, quicksort and heap sort do not.
- **Comparator sorting in Java:** `Arrays.sort(arr, (a, b) -> Integer.compare(a[0], b[0]))` for `int[][]`. Always use `Integer.compare`, never subtraction.
- **Custom orderings:** Largest Number (compare `a + b` with `b + a` as strings), Merge Intervals (sort by start), Meeting Rooms (sort by start).
- **Lower bound:** comparison sorting needs Ω(n log n) comparisons in the worst case.

## One-page cheat sheet: when to reach for what

| You see... | Think... |
| --- | --- |
| Count pairs with i < j and a\[i\] > a\[j\] | Merge sort (count during merge) |
| Sort a linked list | Merge sort |
| kth largest, average O(n) | Quickselect |
| 0/1/2 or partition around a value | Three-way partition (Dutch flag) |
| Top k, streaming data | Min-heap of size k |
| Merge k sorted inputs | Min-heap |
| Running median | Two heaps |
| Small bounded value range | Counting sort |
| Top k frequent | Bucket by frequency |
| Nearly sorted input | Insertion sort or heap of size k + 1 |
| Intervals, scheduling | Sort by start (or end), then greedy or heap |
| Need stability or multi-key sort | Merge sort or Timsort |

## Revision schedule

- Review on day 1, 3, 7, 14, and 30.
- Each session: cover the code, rewrite each template from memory (paper first, then in a plain editor), then solve one linked problem by modifying a template.
- Mark any template you could not reproduce cleanly and prioritize it next time.
