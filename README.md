# Hardcoded stock prices
stock_prices = {
    "AAPL": 180,
    "TSLA": 250,
    "GOOGL": 140,
    "MSFT": 330,
    "AMZN": 135
}

total_investment = 0

# Number of stocks to enter
n = int(input("Enter the number of stocks: "))

for i in range(n):
    stock = input("\nEnter stock name (AAPL, TSLA, GOOGL, MSFT, AMZN): ").upper()
    quantity = int(input("Enter quantity: "))

    if stock in stock_prices:
        value = stock_prices[stock] * quantity
        total_investment += value
        print(f"{stock}: {quantity} × ${stock_prices[stock]} = ${value}")
    else:
        print("Stock not found!")

print("\nTotal Investment Value = $", total_investment)

# Save result to a text file (optional)
with open("portfolio.txt", "w") as file:
    file.write(f"Total Investment Value: ${total_investment}")

print("Portfolio saved to 'portfolio.txt'")
