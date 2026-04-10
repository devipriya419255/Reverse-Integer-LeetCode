# 🔄 LeetCode 7: Reverse Integer (C++)

A robust implementation to reverse the digits of a 32-bit signed integer while strictly preventing overflow.

## 📖 Problem Description
Given a signed 32-bit integer `x`, return `x` with its digits reversed. If reversing `x` causes the value to go outside the signed 32-bit integer range `[-2^31, 2^31 - 1]`, then return `0`.

### Example
- **Input:** `x = 123`
- **Output:** `321`
- **Input:** `x = -123`
- **Output:** `-321`
- **Input:** `x = 120`
- **Output:** `21`

## 🛠️ Technical Approach
This solution uses a mathematical approach to pop and push digits:
1. **Digit Extraction:** We use the modulo operator (`% 10`) to get the last digit and division (`/ 10`) to remove it.
2. **Overflow Prevention:** Since we must work within 32-bit limits, we check the result **before** multiplying by 10:
   - For positive overflow: `rev > INT_MAX / 10`.
   - For negative overflow: `rev < INT_MIN / 10`.
   - Edge cases for the last digit (e.g., if the value equals the limit but the next digit is > 7 or < -8).
3. **Iterative Construction:** The reversed number is built one digit at a time: `rev = rev * 10 + digit`.

## 📊 Complexity Analysis
- **Time Complexity:** $O(\log_{10}(n))$ — The number of digits in $x$ is approximately $\log_{10}(x)$.
- **Space Complexity:** $O(1)$ — Only a few integer variables are used for the calculation.

## 💡 Key Edge Cases Handled
- **Overflow:** Cases like `1534236469` which exceed 32-bit limits when reversed.
- **Trailing Zeros:** Input `120` correctly becomes `21`.
- **Negative Numbers:** Correctly handles the sign during the modulo operation in C++.
