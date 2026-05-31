# Happy-Number
n = int(input("Enter a number: "))
seen = set()
while n != 1 and n not in seen:
    seen.add(n)
    s = 0
    while n > 0:
        digit = n % 10
        s += digit * digit
        n //= 10
    n = s
if n == 1:
    print(True)
else:
    print(False)
