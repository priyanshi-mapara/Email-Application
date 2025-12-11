# Email Application

A simple Java console application for generating company email accounts. It prompts for a new employee's department, creates a company email address, generates a random password, and displays mailbox details.

## Project structure

```
Email-Application/
└── Email/
    └── src/
        └── Emailapp/
            ├── Email.java       # Employee email account logic
            └── Emailapp.java    # Application entry point
```

## Prerequisites

- Java Development Kit (JDK) 8 or later available on your `PATH`.

## Running the application

1. Open a terminal in the project root (`Email-Application/`).
2. Compile the sources from the `Email/src` directory so the package paths resolve correctly:

   ```bash
   cd Email/src
   javac Emailapp/Email.java Emailapp/Emailapp.java
   ```

3. Run the compiled application from the same directory:

   ```bash
   java Emailapp.Emailapp
   ```

The program will ask for a department code, generate a password, and print the employee's account details.

## Customization tips

- Update `CompanyName`, default password length, or mailbox capacity in `Email.java` to change account defaults.
- Adjust the department options and codes in `Email.java`'s `setDept()` method to match your organization's structure.
- Modify `Emailapp.java` to prompt for names dynamically instead of using the sample data.

## License

This project is provided as-is for demonstration purposes. No specific license has been declared.
