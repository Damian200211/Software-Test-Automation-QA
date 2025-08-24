# Software-Test-Automation-QA

# Software Testing

This project was all about building a contact manager in Java, but the real lesson was learning how to make sure my code is solid, secure, and actually does what users need. Here’s what I learned.

The biggest change for me is that I now think about testing before I even start coding. My first question isn't "how do I build this?" but "how will I know this works?" I start with the user requirements and break them down into small, simple rules. For example, a rule might be "a contact ID must be unique" or "a phone number must be exactly 10 digits."

Thinking this way forces me to design the software better. To make testing easier, I separated the code into logical parts: one class for the Contact data itself and another (ContactService) to handle the logic. It just makes everything cleaner and easier to manage.

For me, the key to building functional and secure software is turning those rules into automated tests. I wrote a bunch of tests that checked not only the "happy path" (when everything goes right) but also what happens when things go wrong.

This is also how I handled security. I learned that a huge part of writing secure code is simply being strict about the data you allow. I wrote specific tests that tried to create a contact with a first name that was too long or a phone number with too few digits. When those tests confirmed that my program rejected the bad data, I knew my validation was working.

My main takeaway is that testing isn't just a final step you do at the end. It's a core part of the entire process that gives you confidence that your code is functional, secure, and ready for users.
