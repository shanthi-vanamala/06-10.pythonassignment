# 1. Right Triangle Star Pattern
n = 5
for i in range(1, n+1):
    print("*" * i)

# 2. Inverted Triangle Star Pattern
for i in range(n, 0, -1):
    print("*" * i)

# 3. Pyramid Star Pattern
for i in range(1, n+1):
    print(" " * (n-i) + "*" * (2*i-1))

# 4. Diamond Star Pattern
for i in range(1, n+1):
    print(" " * (n-i) + "*" * (2*i-1))
for i in range(n-1, 0, -1):
    print(" " * (n-i) + "*" * (2*i-1))

# 5. Increasing Number Triangle
for i in range(1, n+1):
    for j in range(1, i+1):
        print(j, end=" ")
    print()

# 6. Repeating Row Number Pattern
for i in range(1, n+1):
    print((str(i) + " ") * i)

# 7. Inverted Number Pattern
for i in range(n, 0, -1):
    for j in range(1, i+1):
        print(j, end=" ")
    print()

# 8. Floyd’s Triangle
num = 1
for i in range(1, n+1):
    for j in range(1, i+1):
        print(num, end=" ")
        num += 1
    print()
    
# 9. Alphabet Right Triangle
ch = 65  # ASCII for 'A'
for i in range(1, n+1):
    for j in range(1, i+1):
        print(chr(ch), end=" ")
    ch += 1
    print()

# 10. Continuous Alphabet Pattern
ch = 65
for i in range(1, n+1):
    for j in range(1, i+1):
        print(chr(ch), end=" ")
        ch += 1
    print()

# 11. Inverted Alphabet Triangle
for i in range(n, 0, -1):
    ch = 65
    for j in range(1, i+1):
        print(chr(ch), end=" ")
        ch += 1
    print()
