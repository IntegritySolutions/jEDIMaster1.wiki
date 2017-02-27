# Introduction
Integrity Solutions is in the process of creating a high-quality, professional application for use in production environments within the manufacturing industry. Because of this, we have created very strict coding style guidelines that **must** be followed by contributors to our Project.

## Code Style
We believe in freedom when it comes to coding. However, we also believe in consistency, as this leads to more easily maintained code. Therefore, we ask that each contributing developer use consistent conventions throughout their code.

### Indentation
Integrity Solutions use four (4) character indentations. We also have our code editor set to convert `tab`s to spaces. By doing this, all of our code is neat in appearance and easy to read.

*Example*:

    public class MyClass {
        // Private Member Fields
        private int counter;
        private String desc;
    
        public MyClass() {
            // Initialize the fields.
            counter = 0;
            desc = null;
        }
    }
----

The indentations in the above example are four (4) characters, which is plenty to be able to decipher the outline of the example class. Using more characters for indentation makes following the next rule a more difficult proposition.

### 80 Character Margins
We believe in keeping, as much as possible, inside of eighty (80) character margins. This allows for cleaner printing when we create hard copies of our code for copyrighting. Java is a great language for allowing this, as executable lines of code are terminated by the semicolon ("`;`"), rather than by a line return. Therefore, if you are using a method from some class, such as centering a window on the screen, you can easily break your line at or prior to the eighty (80) character margin.

*Example*:

    public void centerWindow(JFrame win) {
        int x = 0;    // The x location for 
                      //+ centering.
        int y = 0;    // The y location for 
                      //+ centering.
        Dimension dim;    // A Dimension for 
                          //+ storing the 
                          //+ screen size.
    
        // Get the screen size from the host 
        //+ system.
        dim = Toolkit.getDefaultToolkit()
              .getScreenSize();
        
        // Find out the height and width of 
        //+ the screen from the Dimension 
        //+ object.
        x = dim.width;
        y = dim.height;
        
        // Get the centered x position.
        x = (x - win.getWidth) / 2;
        y = (y - win.getHeight) / 2;
        
        win.setLocation(x, y);
    }
----

Though the above example is contrived, you can see how executable lines of code can be broken when they will exceed the desired margin. Obviously, in the editor, you would go as close to the eighty (80) character margin as possible, without going past it.

Because I showed comments in the two examples above, now would probably be a good time to discuss them.

### Comments
We believe in commenting our code...**over commenting**, actually. Comments are stripped out of the source files by the compiler, therefore, they *do not* increase the overall size of the compiled and packed `jar` file. Because of this, we like comments to be very detailed.

There are multiple ways to comment your code, but we only *require* **two** comments, and leave it up to your tastes for the others.

#### Required Comments
The only comments that are **required** by Integrity Solutions are `JavaDoc` and source file comments. 

##### JavaDoc Comments
We require this style of comment in the following instances:

###### At the `class` level:  
    /**
     * Generally describe your class in one sentence.
     * <p>
     * Then give more details, as necessary about your class, its fields and 
     * functions/methods.
     *
     * @author YourUserNameHere
     * @version CurrentVersion
     * @since OriginalVersion
     * {whatever other JavaDoc annotations are necessary}
     */
     public class MyClass {...}
###### At the `member field` level:  
    /**
     * Generally describe your member field in one sentence.
     * <p>
     * Provide more detail, including data type, if necessary.
     */
    public String field;
###### At the `function` or `method` level:  
    /**
     * Generally describe your method or function in one sentence.
     * <p>
     * Provide more detail about your method or function.
     *
     * @param paramName Descriptive text about the param.
     * @returns Descriptive text about the return type and data.
     * @author {YourNameHere}, if added to a class written by another
     *                         contributor/developer.
     * @since {VersionFunctionAdded}
     */
     public boolean isValid(String docType) {...}

##### Source File Comments
For each source file (`*.java`), we require the following comments at the top of the file:

    /* {FileName.java}
     * One sentence to generally describe the class, enum, interface, etc. for
     * which this file is the source.
     *
     * Copyright (c) 2017 Integrity Solutions
     *
     *    This program is free software: you can redistribute it and/or modify
     *    it under the terms of the GNU General Public License as published by
     *    the Free Software Foundation, either version 3 of the License, or
     *    (at your option) any later version.
     *
     *    This program is distributed in the hope that it will be useful,
     *    but WITHOUT ANY WARRANTY; without even the implied warranty of
     *    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
     *    GNU General Public License for more details.
     *
     *    You should have received a copy of the GNU General Public License
     *    along with this program.  If not, see <http://www.gnu.org/licenses/>.
     */

The first line should include the "Bob Hopes" (`{` and `}`), with the file name and extension inside of them. The next line should be a brief description of the file contents, followed by a blank line. Then comes the copyright information line, followed by a blank line. Lastly, the snippet of the GNU General Public License that protects this source code.

*Note*: As long as you are contributing to this Project, Integrity Solutions *will be* the copyright holder for your work. However, all of the protections of the GPL still cover you as a developer, so you will be able to reuse your source code, as well as any of the source code from this Project, in other projects to which you contribute.

#### Code Comments
In the above examples, we have seen `JavaDoc` comment blocks, `C`-style comment blocks and `C++` single line comment blocks. As long as you follow the rules and place the required comments where they need to be, the rest of the commenting is up to you. However, we cannot stress enough: Comment, *Comment*, **COMMENT**.

One of our worst pet peeves is code that was not commented and is very obtuse. Even though we like code to be written in such a manner as to be clear, we can't always have it that way. Therefore, regardless of how "straight-forward" the code may seem at the time we write it, we still want to comment it so we will understand, if not what the code is doing, our thought process(es) at the time we wrote it. By having quality comments on all of our code, we will have an easier time maintaining it moving forward.

##### Valid Commenting Styles

###### `C++` single line comments:
    int x = j + 8 / 3; // A stupid construct for an example.
    
    // Need to add 8 to x, then divide it by 3.
    x = (x + 8) / 3;
###### `C`-style or multi-line comments:
    /* `j` represents the number of joints in the human body */
    
    /**********************************************************
     * Need to figure out the mod of the value passed in so we*
     * can set the background color of even-numbered rows to  *
     * pale yellow.                                           *
     *********************************************************/
    if ( x % 2 == 0 ) {
        /* Set the background color of the current table row to
         * pale yellow.
         */
        ...
    }
As you can see, you can layout these comments any way you desire, we just ask that you be consistent.
###### Use the `C++` single line comment token for multiple lines of comments:
    // If you are going to use the C++ single line comment token
    //+ for multi-line comments, we only ask that you append a 
    //+ plus (+) sign to the comment token for each additional
    //+ line of comment, so that it is visually clear that this
    //+ is one long comment and not multiple comments.
    // Thank you.

### Imports
When developing Java programs, the `import` statement is used to bring in foreign classes and methods. This is a very common practice in programming in general, and specifically in Java programming. I mean, why reinvent the wheel if it is already out there somewhere in a package created by Oracle or Apache?

When using the foreign classes and their methods, we need to be careful as to how we import them. For example, if we are doing some mathematical operations and need to find the cosine of some number, we don't need to figure that out from scratch, we can just use the `Math` class' `cos()` function to find it. However, the way in which we access that function can spell death for readability of our code.

##### Function Access
Using the above cosine example, let's see which looks better:

    import java.lang.Math;
    
    public class DoMath {
    
        public double getCosine(double y) {
            return cos(y);
        }
    }
~~ OR ~~  

    public class DoMath {
        
        public double getCosine(double y) {
            return Math.cos(y);
        }
    }
~~ OR ~~  

    public class DoMath {
        
        public double getCosine(double y) {
            return java.lang.Math.cos(y);
        }
    }

Obviously, the second and third examples are the better coding style. Therefore, it can be understood that if you are simply accessing a `static` method of a class, it would be preferable to include a fully qualified method name using the dot (.) notation.

Alternatively, if you are going to be using a class within your code, you would want to import that class into the project:

    import java.lang.StringBuilder;
    
    public class StringManipulator {
        private StringBuilder sb;
        
        public String buildString() {
            this.sb.append("This is a test!\n\t");
            this.sb.append("This is only a test...");
            
            return this.sb.toString();
        }
    }
~~ Compared to the more clunky style ~~  

    public class StringManipulator {
        private java.lang.StringBuilder sb;
        
        public String buildString() {
            this.sb.append("This is a test!\n\t");
            this.sb.append("This is only a test...");
            
            return this.sb.toString();
        }
    }

In this scenario, it makes more sense to `import` the `StringBuilder` class from the `java.lang` package. The reason being, you are using the class as a whole and not just some `static` method of it. Likewise, if you have no `String` objects in your class, but you would like to parse some string in one function, you could do the following:

    public class SomeClass {
        
        public java.lang.String[] getFields(java.lang.String line) {
            return java.lang.String.split(line, '\\*');
        }
    }
But isn't this next one more readable?

    import java.lang.String;
    
    public class SomeClass {
    
        public String[] getFields(String line) {
            return String.split(line, "\\*");
        }
    }

It's important for each contributor to look at the situation and use the best possible method to improve on the readability and maintainability of the code.

# Conclusion
Though we do have rules, they are not many. As long as everyone follows them, our code will remain of the highest quality and everyone will get credit for the work they do.

Now that we've got all of this bureaucracy out of the way, ***let's have some fun coding...*** 