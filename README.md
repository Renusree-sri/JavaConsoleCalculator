Part 1: Install Tools
🔹 Step 1: Install Java JDK

    Go to: https://www.oracle.com/java/technologies/javase-downloads.html

    Download Java SE Development Kit (JDK) – choose the version for your OS (Windows/Mac/Linux).

    Install it like a normal software.

🔸 To check if it's installed:

    Open Command Prompt (cmd) and type:

    java -version

    You should see something like:

    java version "21.0.1" (or similar)

🔹 Step 2: Install VS Code

    Go to: https://code.visualstudio.com/

    Download and install for your OS.

🔹 Step 3: Install Java Extension in VS Code

    Open VS Code

    Click on the Extensions icon (left bar or Ctrl+Shift+X)

    Search for Java Extension Pack

    Click Install – it will add all needed Java tools.

✅ Part 2: Create Your Calculator Project
🔹 Step 4: Open VS Code Folder

    In VS Code, go to File > Open Folder

    Create and select a folder like: JavaCalculator

🔹 Step 5: Create a Java File

    In Explorer (left side), click New File

    Name it: Calculator.java

🔹 Step 6: Copy & Paste Java Code

    Paste this code inside Calculator.java:

import java.util.Scanner;

public class Calculator {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        boolean keepRunning = true;

        while (keepRunning) {
            System.out.println("Choose operation: +, -, *, / or type 'exit' to quit:");
            String input = scanner.next();

            if (input.equalsIgnoreCase("exit")) {
                keepRunning = false;
                System.out.println("Calculator closed.");
                break;
            }

            System.out.print("Enter first number: ");
            double num1 = scanner.nextDouble();

            System.out.print("Enter second number: ");
            double num2 = scanner.nextDouble();

            switch (input) {
                case "+":
                    System.out.println("Result: " + add(num1, num2));
                    break;
                case "-":
                    System.out.println("Result: " + subtract(num1, num2));
                    break;
                case "*":
                    System.out.println("Result: " + multiply(num1, num2));
                    break;
                case "/":
                    if (num2 != 0) {
                        System.out.println("Result: " + divide(num1, num2));
                    } else {
                        System.out.println("Error: Cannot divide by zero.");
                    }
                    break;
                default:
                    System.out.println("Invalid operation.");
            }
        }

        scanner.close();
    }

    public static double add(double a, double b) {
        return a + b;
    }

    public static double subtract(double a, double b) {
        return a - b;
    }

    public static double multiply(double a, double b) {
        return a * b;
    }

    public static double divide(double a, double b) {
        return a / b;
    }
}

✅ Part 3: Run Your Java Program
🔹 Step 7: Open Terminal in VS Code

    Click on Terminal > New Terminal

    A terminal window opens at the bottom.

🔹 Step 8: Compile the Java Program

Type:

javac Calculator.java

✔ This will create a Calculator.class file in the folder.
🔹 Step 9: Run the Program

Type:

java Calculator

🎉 Now the calculator will start! Try:

    Typing +, -, *, /

    Enter numbers

    Type exit to quit