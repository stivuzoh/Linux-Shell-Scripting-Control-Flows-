# Linux-Shell-Scripting-Control-Flows-
How to use scripting 
# Bash Control Flow Tutorial 🐚

Let's walk through creating and understanding bash scripts with control
flow structures! Each step builds upon the previous one. 🚀

------------------------------------------------------------------------

## Step 1: Creating the Script File 📄

![Step 1](Step1%20Create%20a%20file.png)

We start by creating our script file using the `touch` command:

``` bash
[shaun@devops ~]$ touch control_flow.sh
```

Then we use `read -p` to prompt the user for input and store it in a
variable called `num`. The user enters the number 9.

------------------------------------------------------------------------

## Step 2: Adding Basic Content ✍️

![Step2](Step2%20Content%20added%20and%20script%20executed.png)

We open the script with `vi` editor and add our first lines:

``` bash
#!/bin/bash
read -p " Enter a number:"
```

When we run the script with `sh control_flow.sh`, it prompts for a
number and the user enters 19.

------------------------------------------------------------------------

## Step 3: Adding Echo Command 🗣️

![Step 3](Step3%20Echo%20command%20added.png)

Now we enhance our script by capturing the input in a variable and
displaying it back:

``` bash
#!/bin/bash
read -p " Enter a number:" num
echo " You have entered the number $num "
```

When tested with number 12, it successfully displays:\
`You have entered the number 12` ✅

------------------------------------------------------------------------

## Step 4: Implementing If Statement 🔍

![Step 4](Step4%20if%20;fi%20command.png)

We introduce our first control flow structure - the `if` statement:

``` bash
#!/bin/bash
read -p " Enter a number:" num
echo " You have entered the number $num "
if [ $num -gt 0 ]; then
    echo "The number is positive"
fi
```

Testing with number 3 gives us:\
`The number is positive` ✅

------------------------------------------------------------------------

## Step 5: Adding Elif Statement 🔄

![Step 5](step5%20elif%20statement.png)

We expand our conditional logic with `elif` to handle negative numbers:

``` bash
#!/bin/bash
read -p " Enter a number:" num
echo " You have entered the number $num "
if [ $num -gt 0 ]; then
    echo "The number is positive"
elif [ $num -lt 0 ]; then
    echo " The number is negative "
fi
```

Testing shows:

-   Number 2 → "The number is positive" ✅\
-   Number -2 → "The number is negative" ✅\
-   Number 0 → No output (we haven't handled zero yet)

------------------------------------------------------------------------

## Step 6: Introduction to For Loops 🔁

![Step 6](Step6%20for%20loops.png)

We create our first loop script! Notice there's a small bug here:

``` bash
#!/bin/bash
for i in 1 2 3 4 5
do
    echo " Hello, World! This is message $1 "
done
```

The script uses `$1` instead of `$i`, so it doesn't display the current
iteration number correctly.

------------------------------------------------------------------------

## Step 7: List-Based For Loop 📋

![Step 7](step7%20list%20loop.png)

A cleaner `for` loop that iterates through a list of items:

``` bash
#!/bin/bash
for item in item1 item2 item3; do
    echo $item
done
```

This outputs each item on a new line - simple and effective! ✨

------------------------------------------------------------------------

## Step 8: Range-Based For Loop 🔢

![Step 8](step8%20while%20loop.png)

Using brace expansion to create a number range:

``` bash
#!/bin/bash
for i in {1..5}; do
    echo "This is the number $i"
done
```

This cleanly outputs numbers 1 through 5, each with our message.

------------------------------------------------------------------------

## Step 9: C-Style For Loop 🖥️

![Step 9](step9%20C-loop.png)

Finally, we use a C-style for loop syntax:

``` bash
#!/bin/bash
for (( i=0; i<5; i++)); do
    echo "Number $i"
done
```

This counts from 0 to 4, demonstrating the flexibility of bash loops!

------------------------------------------------------------------------

## 🎉 Summary

Congratulations! You've learned how to:

✅ Create and execute bash scripts 🐚\
✅ Use variables and user input 📥\
✅ Implement conditional statements with `if/elif` 🔍\
✅ Create various types of `for` loops 🔁\
✅ Use different loop syntax styles

These fundamental concepts will help you automate tasks and create more
sophisticated scripts! 💪
