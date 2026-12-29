## Standard Input Output

### Stdin

```dart
// importing dart:io file
import 'dart:io';

void main()
{
    print("Enter your name?");
    
    // Reading name of the Geek
    // null safety in name string
    String? name = stdin.readLineSync(); 

    // Printing the name
    print("Hello, $name! \nWelcome to GeeksforGeeks!!");
}
```

### Stdout

```dart
import 'dart:io';

void main()
{
    // Printing in first way
    print("Welcome to GeeksforGeeks! // printing from print statement");

    // Printing in second way
    stdout.write("Welcome to GeeksforGeeks! // printing from stdout.write()");
}
```

