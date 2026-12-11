# Huffman-Shannon_fano
# Aim:
Consider a discrete memoryless source with symbols and statistics {0.125, 0.0625, 0.25, 0.0625, 0.125, 0.125, 0.25} for its output. 
Apply the Huffman and Shannon-Fano to this source. 
Show that by drawing the tree diagram, and 
Calculate the average code word length, entropy, variance, redundancy, and efficiency.
# Tools Required:
# Program:
```


import numpy as np
import heapq
import matplotlib.pyplot as plt
from itertools import count

# Given probabilities
prob = [0.125, 0.0625, 0.25, 0.0625, 0.125, 0.125, 0.25]

symbols = ['A', 'B', 'C', 'D', 'E', 'F', 'G']

# Arrange probabilities in ascending order
data = sorted(zip(prob, symbols))

# Huffman Coding
heap = []
counter = count()

for p, s in data:
    node = {'symbol': s, 'left': None, 'right': None}
    heapq.heappush(heap, (p, next(counter), node))

# Construct Huffman Tree
while len(heap) > 1:
    p1, _, left = heapq.heappop(heap)
    p2, _, right = heapq.heappop(heap)

    new_node = {
        'symbol': None,
        'left': left,
        'right': right
    }

    heapq.heappush(
        heap, (p1 + p2, next(counter), new_node)
    )

root = heap[0][2]

# Generate Huffman Codes
codes = {}

def generate_codes(node, code):

    if node['symbol'] is not None:
        codes[node['symbol']] = code
        return

    generate_codes(node['left'], code + '0')
    generate_codes(node['right'], code + '1')

generate_codes(root, '')

# Display Code Table
print("HUFFMAN CODING")
print("--------------------------------")

print("Symbol\tProbability\tCodeword\tLength")

lengths = []

for s, p in zip(symbols, prob):
    l = len(codes[s])
    lengths.append(l)

    print(s, "\t", p, "\t\t", codes[s], "\t\t", l)

# Average Codeword Length
L = sum(p * l for p, l in zip(prob, lengths))

print("\nAverage Codeword Length:")
print("L =", L, "bits/symbol")

# Entropy
H = sum(p * np.log2(1/p) for p in prob)

print("\nEntropy:")
print("H =", H, "bits/symbol")

# Variance
variance = sum(
    p * (l - L)**2
    for p, l in zip(prob, lengths)
)

print("\nVariance:")
print("Variance =", variance, "bits^2")

# Efficiency
efficiency = H / L

print("\nEfficiency:")
print("Efficiency =", efficiency * 100, "%")

# Redundancy
redundancy = 1 - efficiency

print("\nRedundancy:")
print("Redundancy =", redundancy)

# Draw Huffman Tree
fig, ax = plt.subplots(figsize=(10, 6))

positions = {}
leaf_count = [0]

def get_positions(node, depth=0):

    if node['symbol'] is not None:
        x = leaf_count[0]
        leaf_count[0] += 1
    else:
        left_x = get_positions(node['left'], depth + 1)
        right_x = get_positions(node['right'], depth + 1)
        x = (left_x + right_x) / 2

    positions[id(node)] = (x, -depth)
    return x

get_positions(root)

def draw_tree(node):

    x, y = positions[id(node)]

    if node['symbol'] is not None:
        label = node['symbol']
    else:
        label = str(
            sum(
                p for p, s in zip(prob, symbols)
                if s in get_leaves(node)
            )
        )

    ax.scatter(x, y, s=600)
    ax.text(x, y, label, ha='center', va='center',
            color='white', fontsize=10)

    if node['left'] is not None:
        lx, ly = positions[id(node['left'])]
        ax.plot([x, lx], [y, ly])
        ax.text((x+lx)/2, (y+ly)/2, '0')
        draw_tree(node['left'])

    if node['right'] is not None:
        rx, ry = positions[id(node['right'])]
        ax.plot([x, rx], [y, ry])
        ax.text((x+rx)/2, (y+ry)/2, '1')
        draw_tree(node['right'])


def get_leaves(node):

    if node['symbol'] is not None:
        return [node['symbol']]

    return (
        get_leaves(node['left']) +
        get_leaves(node['right'])
    )


draw_tree(root)

ax.set_title("Huffman Coding Tree")
ax.axis('off')
plt.tight_layout()
plt.show()

```
# Calculation:

<img width="371" height="589" alt="image" src="https://github.com/user-attachments/assets/742a1c88-fb9a-4c0a-8d01-addb5e19771e" />
<img width="380" height="300" alt="image" src="https://github.com/user-attachments/assets/5b038fa4-6d0d-4fd4-ad79-c7c989baf791" />

# Output

<img width="421" height="549" alt="image" src="https://github.com/user-attachments/assets/2f6ba2d5-e8cc-4c34-bda6-4ca492ac5d9f" />

 
# Results:
```
Write the conclusion
```
