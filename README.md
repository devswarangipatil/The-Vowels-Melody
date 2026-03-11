# The-Vowels-Melody

You are given a string s of length n, consisting of lowercase English letters.

We define a valid subarray (substring) as one where the parity (even/odd) of occurrences of all vowels (a, e, i, o, u) is the same.

That means either all five vowels occur an even number of times, or all five occur an odd number of times in that substring.

Your task is to determine the total number of valid substrings of s.


Input
6
abcabc
Output
9
Explanation
"b" (Index 2 to 2)
"c" (Index 3 to 3)
"bc" (Index 2 to 3)
"b" (Index 5 to 5)
"c" (Index 6 to 6)
"bc" (Index 5 to 6)
"abca" (Index 1 to 4)
"abcab" (Index 1 to 5)
"abcabc" (Index 1 to 6)

from collections import defaultdict

def count_valid_substrings(n, s):
    # Map vowels to bit positions
    vowel_map = {'a':0, 'e':1, 'i':2, 'o':3, 'u':4}
    
    # Frequency of masks
    freq = defaultdict(int)
    freq[0] = 1  # empty prefix
    
    mask = 0
    result = 0
    
    for ch in s:
        if ch in vowel_map:
            # Flip the corresponding bit
            mask ^= (1 << vowel_map[ch])
        
        # For all valid masks: either all even (0b00000) or all odd (0b11111)
        # Check if current mask itself is valid
        # But we can count substrings by prefix frequencies
        # Valid substring if prefix_mask ^ current_mask == 0b00000 or 0b11111
        result += freq[mask]  # all even
        freq[mask] += 1
    
    # Now we need to consider substrings where all vowels are odd
    # Shift all masks by 0b11111 and check again
    mask = 0
    freq2 = defaultdict(int)
    freq2[0] = 1
    for ch in s:
        if ch in vowel_map:
            mask ^= (1 << vowel_map[ch])
        # Shift mask by 0b11111 to consider odd case
        result += freq2[mask ^ 0b11111]
        freq2[mask] += 1
    
    return result

# Input reading
n = int(input())
s = input().strip()

print(count_valid_substrings(n, s))
