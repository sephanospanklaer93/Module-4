# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program

```python
import math

class cse:
    def mech(self, r):
        area = math.pi * (r ** 2)
        return area

radius = float(input("Enter the radius of the circle: "))

obj = cse()

result = obj.mech(radius)

print("Area of the circle:", result)
```

## Output
<img width="380" height="63" alt="749473052-ebddbe33-2532-4199-b8e3-fa66bfeca54a" src="https://github.com/user-attachments/assets/25c9ecbb-537f-4e55-8ee9-38c9a708276b" />

## Result
program has been executed successfully
