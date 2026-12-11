# Week 4: XML vs JSON comparison

Team members: Ben Woodward , NAWAPAT LIMPITSATIEN 

Open `patients.xml` (Week 3 format) and `patients.json` (this week) side by side. Both files describe the same two fictional patients. Replace each `___` with your answer, then commit with the message `Complete XML vs JSON comparison`.

## 1. Identifiers and status

How does each format store a patient's `id` and `status`?

- XML: Stores the patient's ID and status as attributes inside the opening patient tag.
- JSON: Stores the patient's ID and status as key–value pairs inside a patient object 

## 2. Lists

How does each format store Amina Noor's list of allergies?

- XML: Uses a parent `<allergies>` element containing repeated `<allergy>` elements.
- JSON: Uses an array `[]` containing multiple allergy strings.

## 3. Size

Copy the numbers from the **XML vs JSON size** panel on your live site.

- patients.xml: 912 characters
- patients.json: 866 characters
- patients.json minified: 576 characters

Why is the indented JSON file larger than the minified version, and which one would a web API usually send?

The indented JSON file is larger because it contains extra spaces, indentation, and line breaks to make the code easier to read. Minified JSON removes the unnecessary whitespace, making the file smaller. Web APIs usually send compact JSON to reduce the amount of data transferred.

## 4. Special characters

In Week 3 you had to write `&amp;` for the ampersand in "Sepsis & dehydration". What does JSON need for the same text? Which characters must be escaped inside a JSON string? 

JSON needs nothing special for the &. You can write "Sepsis & dehydration" exactly as it is. 

Characters that must be escaped inside a JSON string:

the double quote " "
the backslash \ \
control characters (\n) or (\t)

___

## 5. Each student explains one nested value

Write the full path from the top of `patients.json` to one nested value, and the value it returns. Example: `clinic.patients[0].contact.phone` returns `"555-0142"`. Each student picks a different value.

| Student | Path | Value |
| --- | --- | --- |
| Ben Woodward| clinic.patients[1].contact.preferredLanguage | "English" |
| Nawapat Limpitsatien | clinic.patients[0].observations[1].value | 39.1 |
| Nawapat Limpitsatien | clinic.patients[0].allergies[1] | "latex" |

## 6. Which format would you choose?

In one or two sentences: when would your team pick JSON, and when would you still pick XML?

We choose JSON for web apps because it is shorter, works easily with JavaScript, and requires no escaping, While XML is better when comments, attributes, strict validation, or older system compatibility are needed.
___
