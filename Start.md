# Start of the Main file

    public class Main {
        public static void main(String[] args) {//This is the beginn of every file
         //This is a comment but here in comes the Logic of the File
         /*
           This is a multi comment
         */
       }
    }


# Variable Types
* `String` (Text)
* `Int` (Full Numbers)
* `Boolean` (True or false)
* `Double`(numbers with up to 2 Decimals)
* `Float` (numbers with multiple Decimals)
* `Char` (Character)

# Print Functions
Before calling any of these methods, you need to use System.out.<method> to utilize these functionalities (you may need to import something).

* `print` Outputs plain text.
* `println` Outputs plain text with a line break between this and the next line.
* `printf` Outputs formatted text where you can insert variables into the text along with other formatting options, which you will learn about later.

So the use of them is:
	
    public class Main {
	    public static void main(String[] args) {
		    System.out.println("Hello World");
	    }
    }

# Math Functions
* `+` (Addition)
* `-` (Subtraction)
* `*` (Multiplication)
* `/` (Division)
* `%` (Modulo: Returns true if the first number is divisible by the second without any remainder, e.g., 4 % 2 evaluates to true)

# If statements
if statements have about 3 parts 
* `if`
* `else`
* `else if`

When used in a conditional statement, it evaluates the value within the parentheses to determine if it's true or false, essentially functioning as a boolean.

U can use them like this:

	public class Main {
	    public static void main(String[] args) {
	        if(2 == 2){
		    System.out.println("True");
	        }
	    }
	}

# Switch/-Case statements
The switch statement functions similarly to if statements. If the number or string matches the one specified in a case, the switch statement will execute the corresponding code.

* `switch`
* `case`
* `default`

U need to break the cases to use others

U can use them like this:


	public class Main {
		public static void main(String[] args) {
		    switch(x){
			case (x == null):
				System.out.println("The number doesnt have a value");
			break;
			case 1:
				System.out.println("The number is 1");
			break;
			case 2:
				System.out.println("The number is 2");
			break;
			case 3:
				System.out.println("The number is 3");
			break;
			default:
				System.out.println("Please give the x a value ");
			break;
			}
		}
	}