# Best-time-to-buy-and-sell-stock
class Solution(object):     def maxProfit(self, prices):         min_price = float('inf')         max_profit = 0                  for p in prices:             if p &lt; min_price:                 min_price = p             else:                 max_profit = max(max_profit, p - min_price)                  return max_profit
