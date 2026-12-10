# B8A1 — Problem Solving with TypeScript & OOP

This repository contains eight solutions from the first three modules of the TypeScript course, along with two blog posts in Bangla. The exercises cover typed function parameters and return values, working with arrays, class inheritance, and asynchronous validation with promises.

[View all eight solutions](./solutions.ts)

## Problem overview

| Problem | Function or class | What it does |
| --- | --- | --- |
| 1 | `multiplyValue` | Multiplies a number by the given multiplier. The multiplier defaults to 2 when omitted. Passing 0 returns 0. |
| 2 | `processInput` | Trims and lowercases strings, multiplies numbers by 10, and converts booleans to `"Active"` or `"Inactive"`. |
| 3 | `formatCoordinate` | Reads a location name, latitude, and longitude from a readonly tuple and formats them as a string without rounding the coordinates. |
| 4 | `concatenateArrays` | Combines arrays of the same element type into a new array, preserving the original order. |
| 5 | `getPopularCourses` | Returns a new array of published courses whose enrollment meets or exceeds the given minimum. |
| 6 | `pluckValues` | Collects one property from each object in order, such as the names in a list of students. |
| 7 | `Employee` and `Manager` | A manager inherits the method that reports an employee’s name and base salary, and adds a method that reports the manager’s department. |
| 8 | `validateAgeAsync` | Resolves with `"Access Granted"` after one second for ages 18 and above. For anyone under 18, it immediately rejects with an `Error`. |

## Blog posts in Bangla

1. [When should you use `type` or `interface` in TypeScript?](./type-vs-interface.md) — Uses a student record and its allowed shift values to explain when to choose each.
2. [How do union and intersection types work together in an online order?](./union-and-intersection.md) — Shows how an order can accept either a phone number or an email address while always requiring an order ID.