from collections import defaultdict
from math import gcd

nums = [3, 1, 2, 2, 2, 1, 3]
k = 2

ans = 0
groups = defaultdict(lambda: defaultdict(int))

for i, x in enumerate(nums):
    g = gcd(i, k)

    for g2, cnt in groups[x].items():
        if (g * g2) % k == 0:
            ans += cnt

    groups[x][g] += 1

print("Input:")
print("nums =", nums)
print("k =", k)
print("\nOutput:")
