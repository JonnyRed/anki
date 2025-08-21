# Anki Class Structure

## Class Descriptions

### Key Concepts

#### 1. NoteType (a.k.a. Note Model)

- **What it is**: The complete definition of a note's structure

- **Contains**:
  - **Fields**: The data fields (e.g., Front, Back, Example)
  - **Card Templates**: One or more card templates that define how cards are generated

#### 2. CardType (a.k.a. Card Template)

- **What it is**: A template that defines how a single card type looks

- **Contains**:
  - **Front Template (qfmt)**: How the question side is displayed
  - **Back Template (afmt)**: How the answer side is displayed
  - **Styling**: CSS for the card's appearance
  - **Optional**: Conditional logic for when to generate this card

#### 3. Card

- **What it is**: An actual flashcard instance that gets reviewed

- **Properties**:
  - References a specific CardType
  - Contains the actual content from the note's fields
  - Tracks review history and scheduling

## Common Note Type Examples

### 1. Basic Note Type

- **Use Case**: Simple front-to-back flashcards

- **Fields**:
  - `Front`: Question or term
  - `Back`: Answer or definition

- **Card Templates**:
  - **Front Template**: `{{Front}}`
  - **Back Template**: `{{FrontSide}}\n\n---\n\n{{Back}}`

- **Example**:
  - Front: "What is the capital of France?"
  - Back: "Paris"

### 2. Basic (and Reversed Card)

- **Use Case**: Bidirectional learning (term→definition and definition→term)

- **Fields**:
  - `Front`: Term
  - `Back`: Definition

- **Card Templates**:
  - **Card 1**: Front → Back
    - Front: `{{Front}}`
    - Back: `{{FrontSide}}\n\n---\n\n{{Back}}`
  - **Card 2**: Back → Front
    - Front: `{{Back}}`
    - Back: `{{Front}}`

- **Example**:
  - Front: "Bonjour"
  - Back: "Hello"

### 3. Cloze Deletion

- **Use Case**: Fill-in-the-blank style cards

- **Fields**:
  - `Text`: Content with {{c1::cloze}} deletions
  - `Extra`: Additional information (optional)

- **Card Template**:
  - Front: `{{cloze:Text}}`
  - Back: `{{cloze:Text}}\n\n---\n\n{{Extra}}`

- **Example**:
  - Text: "The {{c1::mitochondria}} is the powerhouse of the cell."
  - Extra: "Discovered by Albert von Kölliker in 1857."

### 4. Language Learning (with Audio)

- **Use Case**: Language vocabulary with pronunciation

- **Fields**:
  - `Word`: Target language word
  - `Meaning`: Native language translation
  - `Example`: Example sentence
  - `Audio`: Pronunciation (optional)

- **Card Template**:
  - Front: `[sound:{{Audio}}] {{Word}}`
  - Back: `{{Word}}\n\n{{Meaning}}\n\n<i>{{Example}}</i>`

- **Styling**:
  
  ```css
  .card {
    font-family: Arial;
    text-align: center;
    font-size: 20px;
  }
  ```

### 5. Image Occlusion Enhanced

- **Use Case**: Learning from diagrams and images

- **Fields**:
  - `Image`: The base image
  - `Header`: Title/context (optional)
  - `Footer`: Additional notes (optional)

- **Card Template**:
  - Front: `{{#Header}}{{Header}}\n\n{{/Header}}\n{{Image}}\n\n{{#Footer}}{{Footer}}{{/Footer}}`
  - Back: Same as front (reveals occluded areas)

- **Example**:
  - Image: Diagram of human heart with labeled parts
  - Header: "Human Heart Anatomy"

## Note Types in Depth

### Core Components of a Note Type

1. **Fields**
   - Define the data structure of your notes
   - Each field has a name and can contain any text or media
   - Common field types:
     - Text (plain, rich, or HTML)
     - Images
     - Audio
     - LaTeX (for mathematical formulas)
     - Tags (for organization)

2. **Card Templates**
   - Define how notes are transformed into cards
   - Consist of:
     - Front Template (question)
     - Back Template (answer)
     - Styling (CSS)
   - Can include conditional logic for dynamic content

### Advanced Note Type Features

#### Field Modifiers

- **Field Filters**: Transform field content (e.g., `{{hint:FieldName}}`)
- **Field Styling**: Inline CSS for specific fields
- **Field Ordering**: Customize the order fields appear in the editor

#### Template Functions

- **Conditionals**: `{{#FieldName}}...{{/FieldName}}`
- **Loops**: `{{#Tags}}{{.}} {{/Tags}}`
- **Special Fields**: `{{Deck}}`, `{{Tags}}`, `{{Type}}`

### Built-in Note Types

1. **Basic**
   - Fields: Front, Back
   - One card type: Front→Back

2. **Basic (and reversed card)**
   - Fields: Front, Back
   - Two card types: Front→Back and Back→Front

3. **Basic (optional reversed card)**
   - Like Basic, but second card is optional
   - Controlled by a third field (usually "Add Reverse")

4. **Cloze**
   - Specialized for fill-in-the-blank
   - Uses `{{c1::cloze text}}` syntax
   - Automatically generates cards for each cloze deletion

### Best Practices

1. **Field Design**
   - Keep field names clear and consistent
   - Use separate fields for atomic pieces of information
   - Consider future flexibility when designing fields

2. **Template Design**
   - Keep templates simple and readable
   - Use shared styling for consistency
   - Test templates with various content lengths

3. **Performance**
   - Limit the number of fields (ideally < 10)
   - Avoid complex template logic when possible
   - Use CSS classes instead of inline styles

### Custom Note Types

Creating a custom note type involves:

1. Defining fields
2. Creating card templates
3. Adding styling
4. Testing with various inputs

Example custom note type for language learning:

- **Fields**:
  - Word (target language)
  - Pronunciation (optional)
  - Definition
  - Example Sentence
  - Image (optional)
  - Tags
- **Card Templates**:
  - Word → Definition
  - Definition → Word
  - Example → Word (cloze)

---

## Detailed Class Descriptions

### NoteType (a.k.a. Note Model)

- **Purpose**: Defines the structure and behavior of notes in a collection
- **Key Attributes**:
  - `name`: Human-readable identifier (e.g., "Basic", "Basic (and reversed card)")
  - `fields`: Collection of field definitions
  - `templates`: Card templates associated with this note type
- **Behavior**:
  - Determines how many cards are generated from each note
  - Defines the fields that make up each note
  - Specifies the card templates used to create cards

### Field

- **Purpose**: Defines a single piece of data within a note
- **Key Attributes**:
  - `name`: Identifier for the field (e.g., "Front", "Back", "Example")
  - `ord`: Position of the field in the note
- **Behavior**:
  - Stores the configuration for how the field should be displayed and edited
  - Can have custom formatting and styling

### CardType (a.k.a. Card Template)

- **Purpose**: Defines how cards are generated from notes
- **Key Attributes**:
  - `name`: Template name (e.g., "Card 1", "Card 2")
  - `qfmt`: Question format template
  - `afmt`: Answer format template
- **Behavior**:
  - Specifies the front and back content of each card
  - Can include conditional logic for card generation
  - References fields from the note type

### Note

- **Purpose**: Represents a single piece of information to be learned
- **Key Attributes**:
  - `id`: Unique identifier
  - `fields`: Collection of field values
  - `tags`: Categorization labels
  - `guid`: Global unique identifier
- **Behavior**:
  - Contains the actual content to be learned
  - Can generate one or more cards based on its note type
  - Tracks learning statistics at the note level

### FieldValue

- **Purpose**: Stores the actual content of a field for a specific note
- **Key Attributes**:
  - `value`: The text content of the field
  - `field`: Reference to the field definition
- **Behavior**:
  - Contains the user-provided content
  - Can include HTML and CSS for rich text formatting
  - May contain media references (images, audio, etc.)

### Card

- **Purpose**: Represents a single flashcard to be reviewed
- **Key Attributes**:
  - `id`: Unique identifier
  - `due`: When the card is next due for review
  - `interval`: Current spacing interval in days
  - `ease`: Current ease factor
  - `type`: Card type (new, learning, review, relearn)
- **Behavior**:
  - Tracks review history and scheduling
  - Contains the rendered HTML for display
  - Manages the learning state (new, learning, review, relearn)

## ASCII Class Diagram

```
+-----------+     +-----------+     +-----------+
| NoteType  |<>---|  Field    |     |   Note    |
+-----------+ 1   +-----------+     +-----------+
| - name    |     | - name    |     | - id      |
+-----------+     +-----------+     +-----------+
      |                 |                 |
      |                 |                 | 1
      |                 |                 |
      | 1               | 1               |
+-----------+     +-----------+     +-----------+
| CardType  |<>---| NoteType |<-----|  Note     |<>---*---+
+-----------+ 1   +-----------+ 1    +-----------+ 1       |
| - name    |     | - noteType|      | - cardType|         |
+-----------+     +-----------+      +-----------+         |
                                                          |
+-----------+                                    +-----------+
|   Card    |<-----------------------------------|FieldValue |
+-----------+                                    +-----------+
| - front   |                                    | - value   |
| - back    |                                    | - field   |
+-----------+                                    +-----------+
         ^                                                   |
         |                                                   |
         +---------------------------------------------------+
```

## Mermaid Class Diagram

## Class Diagram

```mermaid
classDiagram
    class NoteType {
        +String name
    }

    class Field {
        +String name
    }

    class CardType {
        +String name
    }

    class Note {
        +String id
    }

    class FieldValue {
        +String value
    }

    class Card {
        +String front
        +String back
    }

    NoteType "1" o-- "*" Field : has
    NoteType "1" o-- "1" CardType : has
    NoteType "1" -- "1" Note : is of
    Note "1" *-- "*" FieldValue : contains
    Note "1" -- "1" CardType : applies
    Note "1" -- "2" Card : generates
    FieldValue "1" -- "1" Field : is for
```

## Card Creation Sequence

This sequence diagram illustrates the process of creating a flashcard with:

- Front: "Bonjour"
- Back: "Hello"

```mermaid
sequenceDiagram
    participant U as User
    participant A as App
    participant NT as NoteType
    participant N as Note
    participant F as Field
    participant CT as CardType
    participant C as Card
    
    U->>A: Create note
    A->>NT: Get Basic note type
    NT-->>A: Basic type with 2 fields
    
    A->>N: Create new note
    A->>F: Set Front=Bonjour
    A->>F: Set Back=Hello
    
    A->>CT: Get card templates
    CT-->>A: Basic (and reversed)
    
    A->>C: Generate Front→Back
    A->>C: Generate Back→Front
    
    A-->>U: Note and cards created
```

### Sequence Description

1. User initiates the creation of a new note in the Anki application
2. The application retrieves the Basic note type which includes two fields (Front and Back)
3. A new note is created in the system
4. The Front field is set to "Bonjour"
5. The Back field is set to "Hello"
6. The application checks the card templates from the note type
7. Card 1 is created with Front→Back direction (Bonjour → Hello)
8. Card 2 is created with Back→Front direction (Hello → Bonjour)
9. User receives confirmation that the note and cards were created

```mermaid
classDiagram
    class NoteType {
        +String name
    }

    class Field {
        +String name
    }

    class CardType {
        +String name
    }

    class Note {
        +String id
    }

    class FieldValue {
        +String value
    }

    class Card {
        +String front
        +String back
    }

    NoteType "1" o-- "*" Field : has
    NoteType "1" o-- "1" CardType : has
    NoteType "1" -- "1" Note : is of
    Note "1" *-- "*" FieldValue : contains
    Note "1" -- "1" CardType : applies
    Note "1" -- "2" Card : generates
    FieldValue "1" -- "1" Field : is for
```

## Description

This diagram illustrates the core class structure of an Anki-like flashcard system:

- A `NoteType` contains multiple `Field`s and one `CardType`
- Each `Note` is of a specific `NoteType`
- A `Note` contains multiple `FieldValue`s, each corresponding to a `Field`
- A `Note` applies a `CardType` to generate `Card`s (typically 2 cards per note)
- `Card`s have front and back content

You can view this diagram in any Markdown viewer that supports Mermaid.js, such as GitHub, GitLab, or VS Code with the Mermaid extension.
