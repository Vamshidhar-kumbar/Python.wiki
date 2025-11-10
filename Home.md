Welcome to the Python wiki!

PYTHON PROGRAMS

'''PGMs IN CLASS'''
# 1) WAP to print square of an integer number.
a=int(input("Enter the no.:"))
print(a**2)

# 2) WAP to reverse the string.
r = input("Enter the string: ")
print(r[::-1])

# 3) WAP to find area of rectangle.
l = int(input("Enter the length: "))
b = int(input("Enter the breadth: "))
print(l*b)

# 4) WAP to print sum, difference, product of 3 integer number.
x = int(input("Enter the number: "))
y = int(input("Enter the number: "))
z = int(input("Enter the number: "))
print('Sum = ',x+y+z)
print('Difference = ',x-y-z)
print('Product = ',x*y*z)

# 5) WAP to print the first value of a list collection.
a = eval(input("Enter the list: "))
print(a[0])

# 6) WAP to print square of an integer number only if it is even number.
a=int(input("Enter the no.:"))
if a%2==0:
    print(a**2)
    
# 7) WAP to print the string only if it is having more than 6 characters.
c=input("Enter the String:")
if len(c)>6:
    print(c)

# 8) WAP to print  first character of a string only if the length of the string is even and more than 10 characters.
c=input("Enter the String:")
if len(c)%2==0 and len(c)>10:
    print(c[0])
    
# 9) WAP to print the cube of the integer only if it is present at 1st position of a list collection.
l=eval(input("Enter the list:"))
if type(l[0])==int:
    print(l[0]**3)
  
# 10) WAP to print last character of the string only if it is upper case character.
s=input("Enter the string:")
if 'A' <= s[-1] <= 'Z':
    print(s[-1])

'''TEST / ASSIGNMENT QUESTIONS(11-20)'''
# 11) WAP to print square of an integer number only if it is even number.
a=int(input("Enter the no.:"))
if a%2==0:
    print(a**2)

# 12) WAP to check wheather the character is vowel or not.
c=input("Enter the character: ")
if c in 'AEIOUaeiou':
    print("vowel")

# 13) WAP to print ASCII value of a character only if it is upper case.
c=input("Enter the character: ")
if 'A' <= c <= 'Z':
     print(ord(c))

# 14) WAP to print the cube of the number only if it is divisible by 9 or 6.
num = int(input("Enter a number: "))
if num % 9 == 0 or num % 6 == 0:
    print("Cube:", num ** 3)
    
# 15) WAP to check whether the given integer is 3 Digit number.
n = int(input("Enter a number: "))
if 100 <= n <= 999:
    print("It is a 3-digit number")

# 16) WAP to check whether the last digit of a given number is 5.
n = int(input("Enter a number: "))
if n % 10 == 5:                     # if int(str(n)[-1])==5:
    print("Last digit is 5")

# 17) WAP to check whether the given data is float.
d = input("Enter any data: ")
if type(d) == float:
    print("It is a float value")
    
# 18) WAP to check whether the data is single value data.
d = input("Enter data: ")
if type(d) in [int,float,complex,bool]:
    print("It is single value data")
    
# 19) WAP to check whether the given character is digit or not.
c = input("Enter a character: ")
if '0' <= c<= '9':
    print("It is a digit")
    
# 20) WAP to check whether the given integer is multiple of 3.
n = int(input("Enter a number: "))
if n % 3 == 0:
    print("It is multiple of 3")
    
'''PGMs IN CLASS'''
# 21) WAP to check whether the given integer number is even or odd.
a = int(input("Enter the no.:"))
if a%2==0:
    print("Even number")
else:
    print("Odd number")
    
# 22) WAP to check wheather the given value is Mutable or Immutable
a = eval(input("Enter the value:"))
if type(a) in [list, set, dict]:
    print("Mutable")
else:
    print("immutable")
    
# 23) WAP to print first character of a string only if the last character of the string is digit if not print the string as it is.
s = input("enter the string; ")
if '0' <= s[-1] <= '9':
    print(a[0])
else:
    print(a)

# 24) WAP to print the string as it is if it consists of a middle character if not print the reverse string.
s = input("Enter the string: ")
if len(s)%2 == 1:
    print(s)
else:
    print(s[::-1])

# 25) WAP to check wheather the last value of the tuple is a string with more than 3 characters.
t = eval(input("Enter the tuple: "))
if type(t[-1]) == str and len(t[-1]) > 3:
    print("Greater than 3")
else:
    print(t)

# 26) WAP to check wheather the required key is present in dictionary or not.
k = eval(input("Enter the key:"))
d = eval(input("Enter the Dictionary:"))
if k in d:
    print("key is present")
else:
    print("key is not present")

# 27) WAP to check wheather the entered character is special character or not.
#     (the special character statement should be in the program)
a = input("Enter the string: ")
if not('0'<=a<='9' or 'a'<=a<='z' or 'A'<=a<='Z'):
    print("Special character")
else:
    print("Not a special character")
    
# 28) WAP to check wheather the string is palindrome or not.
s=input("enter the string: ")
if s== s[::-1]:
    print("Palindrome")
else:
    print("Not a Palindrome")

# 29) WAP to check wheather the given character is upper case or lower case or digit or special character.
c = input("Enter the character:")
if 'A' <= c <= 'Z':
    print("Upper Case")
elif 'a' <= c <= 'z':
    print("Lower case")
elif '0' <= c <= '9':
    print("Digit")
else:
    print("Special character")

# 30) WAP to consider an integer input and check wheather the number is having single digit or double digit or triple digit.
n = int(input("Enter the number: "))
if 0 <= n < 10:
    print("Single Digit")
elif 9 < n < 100:
    print("Double Digit")
elif 99 < n < 1000:
    print("Triple Digit")
else:
    print("Greater than 3 digits")

# 31) WAP to find the greatest of 3 integer unique numbers.
a = int(input("Enter the Number:"))
b = int(input("Enter the Number:"))
c = int(input("Enter the Number:"))
if a > b and a > c:
    print(a,"Is greater")
elif b > a and b > c:
    print(b,"Is greater")
else:
    print(c,"Is greater")

# 32) Connsider a list input and print the first value if it is string, if the 1st value is integer print the 
#     remainder when it is divisible by 5, if it is a complex number add 2025 to it, if not print reversed list.
a = eval(input("Enter the list: "))
if type(a[0]) == str:
    print(a[0])
elif type(a[0]) == int:
    print (a[0] % 5)
elif type(a[0]) == complex:
    print (a[0] + 2025)
else:
    print (a[::-1])

# 33) Consider a character input if it is uppercase character convert it into lower case character, if it is lower 
# case character convert it into uppercase character, if it is a digit print the reminder when it is divisible by 3 
# else if it is a special character print its ASCII value.
c = input("Enter the character: ")
if 'A' <= c <= 'Z':
    print(chr(ord(c)+32))
elif 'a' <= c <= 'z':
    print(chr(ord(c)-32))
elif '0' <= c <= '9':
    print(int(c)%3)
else:
    print(ord(c))

# 34) WAP to check the given points are lying in which co-ordinates.
x = int(input("Enter the x-axis: "))
y = int(input("Enter the y-axis: "))
if x>0 and y>0:
    print("1st quardient")
elif x<0 and y>0:
    print("2nd quardient")
elif x<0 and y<0:
    print("3rd quardient")
elif x>0 and y<0:
    print("4th quardient")
elif x == 0 and y == 0:
    print("At Origin")
elif x==0:
    print("point lies on Y-Axis")
elif y==0:
    print("point lies on X-Axis")

# 35) WAP to print the square of an integer number only if it is even number present at first position of list and 
# divisible by 18.
n = eval(input("Enter the list: "))
if type(n[0]) == int:
    if n[0]%2 == 0:
        if n[0]%18 == 0:
            print(n[0] ** 2)
        else:
            print("Not divisible by 18")
    else:
        print("Not an even number")
else:
    print("First position is not number")

# 36) Consider a string input and print the string only if it is palindrome, starting with an upper case character
# and ending with vowel and having minimum 3 character.
s = input("Enter the String: ")
if s == s[::-1]:
    if 'A' <= s[0] <= 'Z':
        if s[-1] in 'AEIOUaeiou':
            if len(s) >= 3:
                print(s)
            else:
                print("Less than 3 Character")
        else:
            print("Not a vowel")
    else:
        print("Not Upper Case")
else:
    print("Not a palindrome")

# 37) Consider marks of a student in 6 subjects display the result with a message based on percentage, find 
# percentage only if a student have scored more than 35 in all the subjects.
m1 = int(input("Enter Subject1 marks: "))
m2 = int(input("Enter Subject2 marks: "))
m3 = int(input("Enter Subject3 marks: "))
m4 = int(input("Enter Subject4 marks: "))
m5 = int(input("Enter Subject5 marks: "))
m6 = int(input("Enter Subject6 marks: "))
if m1>35 and m2>35 and m3>35 and m4>35 and m5>35 and m6>35:
    p = (m1+m2+m3+m4+m5+m6)/6
    print(p)
    if p >= 90:
        print(p,"Distinction")
    elif p >= 80:
        print(p,"Outstanding")
    elif p >= 70:
        print(p,"First Class")
    elif p >= 60:
        print(p,"Second Class")
    elif p >= 50:
        print(p,"Politicion")
    elif p >= 40:
        print(p,"Business Man")
    elif p >= 35:
        print(p,"Pass")
else:
    print("Revaluation")

# 38) WAP to find the greatest of 4 integer unique number (only 2 numbers can be compared in single if condition).
a = int(input("Enter the 1st number: "))
b = int(input("Enter the 2nd number: "))
c = int(input("Enter the 3rd number: "))
d = int(input("Enter the 4th number: "))
if a>b:
    if a>c:
        if a>d:
            print(a,"is Greatest")
        else:
            print(d,"is Greatest")
    elif c>d:
        print(c,"is Greatest")
    else:
        print(d,"is Greatest")
else:
    if b>c:
        if b>d:
            print(b,"is Greatest")
        else:
            print(d,"is Greatest")
    elif c>d:
        print(c,"is Greatest") 
    else:
        print(d,"is Greatest")

# 39) WAP to check wheather the given character is vowel or consonent.
x = input("Enter the character: ")
if x in 'AEIOUaeiou':
    print("Vowel")
else:
    print("Consonent")

# 40) WAP to reverse the value only if the length of the value is even.
a = input("Enter the value: ")
if len(a)%2 == 0:
    print(a[::-1])
else:
    print("Not EVEN")

# 41) WAP to check whether the 1st digit of an integer is even or odd.
n = int(input("Enter the number: "))
x = str(n)
if int(x[0]) % 2 == 0:
    print("1st digit is EVEN")
else:
    print("1st digit is ODD")
    
# 42) WAP to check whether the given integer is palindrome or not.
n = int(input("Enter the number: "))
y = str(n)
if y == y[::-1]:
    print("Palindrome")
else:
    print("Not a Palindrome")

# 43) WAP to consider a string input and check whether ASCII value of 1st character is even or odd.
z = input("Enter the String: ")
if ord(z[0]) % 2 == 0:
    print("Even")
else:
    print("ODD")
    
# 44) Consider a list input print the value at even index only if the length is odd if the length is even print the 
# value at odd index.
x = eval(input("Enter the list: "))
if len(x) % 2 == 1:
    print(x[0::2])
else:
    print(x[1::2])

# 45) Consider two inputs check whether both the values are pointing towards same memory or not.
x = input("Enter the value: ")
y = input("Enter the value: ")
if id(x) == id(y):		# if x in y:
    print("Same memory")
else:
    print("Different memory")
    
# 46) Consider a tuple of length 2 and check whether the tuple is homogenous or heterogenous.
z = eval(input("Enter the tuple: "))
if type(z[0]) == type(z[1]):
    print("Homogenous")
else:
    print("Heterogenous")

# 47) WAP to check whether the given integer number is positive or negative or zero.
x = int(input("Enter the number: "))
if x > 0:
    print("Positive")
elif x < 0:
    print("Negative")
else:
    print("Zero")

# 48) WAP to check whether the given string is a keyword or not.
import keyword
x = input("Enter the string: ")
y = keyword.kwlist
if x in y:
    print("It's a Keyword")
else:
    print("It's not a Keyword")

# 49) WAP to print 'RADHEY' for 10 times.
i=1
while i<=10:
    print('RADHEY')
    i=i+1

# 50) WAP to print 'RCB' for 10 times.
i=1
while i<=10:
    print('RCB')
    i=i+1

# 51) WAP to print all the even numbers between the range of 0 to 10.
i=0
while i<=10:
    print(i)
    i+=2
    
# 52) WAP to print all the odd numbers between the range 0 to 10.
i=1
while i<=10:
    print(i)
    i+=2

# 53) WAP to find the sum of n natural numbers.
n = int(input("Enter the number: "))
i=1
sum=0
while i<=n:
    sum=sum+i
    i=i+1
print(sum)


