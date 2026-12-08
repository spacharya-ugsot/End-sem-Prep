# End-Semester Practice Questions

---

## Q1. Mid-Semester Marks Report (Table)

### Problem
Create the **mid-semester marks report** shown below as an HTML table. The heading **Marks** sits above two sub-headings, and some heading cells stretch across **two rows**, so you will need to merge cells.

### Task
1. Set the page title to **Marks Report**.
2. Build **one table** with exactly the rows and cells shown below:
   * Give the table the caption **Mid-Semester Marks**, using the element meant for table captions.
   * Put the two heading rows inside `thead`, the three student rows inside `tbody` and the last row inside `tfoot`.
   * The **first heading row** holds **Student** (spans **two rows**), **Marks** (spans **two columns**) and **Total** (spans **two rows**).
   * The **second heading row** holds **Theory** and **Practical**.
   * All heading cells must be marked up as **header cells**.
   * The student rows are:

     | Student | Theory | Practical | Total |
     |---|---|---|---|
     | Asha | 70 | 25 | 95 |
     | Ravi | 65 | 20 | 85 |
     | Neha | 72 | 18 | 90 |

   * In the footer row, **Class Average** spans the **first three columns**, followed by a cell with **90**.
   * Do not add any extra or empty cells to fill the gaps.
3. Using **CSS** (an internal style block is fine), give every cell a **1px solid black** border, **collapse** the borders into single lines, add **8px** of padding and **centre** the text. The HTML `border` attribute alone does not count.

### Expected Output
![Q1 output](screenshots/q01.png)

---

## Q2. Job Application Form (Forms & Validation)

### Problem
A company needs a simple **Job Application** page. Build it using the **most suitable HTML form controls** and **built-in HTML validation**, so that incomplete or wrong data cannot be submitted.

### Task
1. Set the page title to **Job Application**, and add a level-1 heading with the same text.
2. Add **one form** containing the fields below. Every field must have a **visible label** that is **linked** to it, using the exact label text given. Do not use placeholder text instead of a label. Put each field on its own line.

| Label | What the field should do | Required? |
|---|---|---|
| **Full Name** | a single-line text field that needs **at least 3** characters | Yes |
| **Phone Number** | a phone-number field that accepts **exactly 10 digits** (use a pattern) | Yes |
| **Years of Experience** | accepts only numbers from **0** to **40** | No |
| **Portfolio Website** | accepts only a valid **web address (URL)** | No |
| **Resume** | lets the user **upload a file**; only **.pdf** files can be chosen | Yes |
| **Cover Letter** | a **multi-line** text area showing **5 rows**, with at most **300** characters | No |

3. Group three options, **Full-time**, **Part-time** and **Internship**, with the caption **Job Type**, using the element meant for grouping related controls. The user must be able to choose **only one** of them, and choosing one is **required**.
4. Group three options, **HTML**, **CSS** and **JavaScript**, with the caption **Skills**. The user may tick **any number** of them (including none).
5. End the form with an **Apply Now** button that submits the form and a **Clear** button that resets it.

Only the fields marked as required should be required.

### Expected Output
![Q2 output](screenshots/q02.png)

---

## Q3. Masala Chai Recipe (Lists & Image)

### Problem
Create a **recipe page** that uses the right **type of list** for each kind of content, and shows a picture of the dish.

### Task
1. Set the page title to **Masala Chai Recipe** and add a level-1 heading with the same text.
2. Below the heading, add an image with the source `https://placehold.co/400x200?text=Masala+Chai`, a width of **400** and a height of **200**, and the alternative text **A cup of hot masala chai**.
3. Add a level-2 heading **Ingredients**, followed by an **unordered list** with these items:
   * Water - 1 cup
   * Milk - 1 cup
   * Tea leaves - 2 teaspoons
   * Sugar - 2 teaspoons
   * Spices: this item contains a **nested unordered list** with **Ginger**, **Cardamom** and **Cloves**.
4. Add a level-2 heading **Steps**, followed by an **ordered list** (numbered 1, 2, 3 …):
   1. Boil the water with the spices.
   2. Add the tea leaves and boil for 2 minutes.
   3. Add milk and sugar.
   4. Boil again, then strain into cups.
5. Add a level-2 heading **Tips**, followed by an **ordered list numbered with lowercase Roman numerals** (i, ii) using an HTML attribute (not CSS):
   * Crush the cardamom for a stronger flavour.
   * Serve hot with biscuits.
6. Add a level-2 heading **Quick Facts**, followed by a **description list** with these term / description pairs:

| Term | Description |
|---|---|
| Preparation Time | 5 minutes |
| Cooking Time | 10 minutes |
| Serves | 2 people |

### Expected Output
![Q3 output](screenshots/q03.png)

---

## Q4. Sunrise College One-Page Site (Anchor Tags)

### Problem
Build a **one-page college website** where a menu jumps to sections on the **same page**, and other links open an external site, download a file, send an email and start a phone call.

### Task
1. Set the page title to **Sunrise College** and add a level-1 heading **Sunrise College** with the id `top`.
2. Below it, add a `nav` containing an unordered list of three links: **About**, **Courses** and **Contact**. Each link must **jump to the matching section** on the same page (step 3 – 5).
3. Add a `section` with the id `about`, containing:
   * a level-2 heading **About Us**
   * a paragraph: **Sunrise College has been teaching students since 1995.**
   * a link **Visit University Portal** to `https://www.example.com` that **opens in a new tab**. For security, also make sure the new page cannot control the original page (use the correct `rel` values).
4. Add a `section` with the id `courses`, containing:
   * a level-2 heading **Courses**
   * an unordered list: **B.Tech**, **BCA**, **MCA**
   * a link **Download Brochure** pointing to `brochure.pdf` that **downloads** the file instead of opening it.
5. Add a `section` with the id `contact`, containing a level-2 heading **Contact** and two paragraphs:
   * a link **Email Us** that opens the user's email app addressed to `admissions@sunrise.edu`
   * a link **Call Us** that starts a phone call to `+919876543210`
6. At the very end of the page, add a link **Back to Top** that jumps back to the main heading.

### Expected Output
![Q4 output](screenshots/q04.png)

---

## Q5. Travel Gallery (Images, Figures & Semantic Layout)

### Problem
Create a **photo gallery page** using **semantic HTML elements**. Each photo has a caption, and clicking a photo opens a **larger version** of it in a new tab.

### Task
1. Set the page title to **Travel Gallery**.
2. Add a `header` containing a level-1 heading **Travel Gallery** and a paragraph **Photos from our college trip.**
3. Add a `main` element containing **three** photos. Each photo must be inside a **`figure`** element, with its caption in a **`figcaption`**.
4. Each image must:
   * have a width of **250** and a height of **150**
   * have meaningful **alternative text** (given below)
   * be **wrapped in a link** that opens the large version of the image in a **new tab**

| Small image (`src`) | Large image (link) | Alt text | Caption |
|---|---|---|---|
| `https://placehold.co/250x150?text=Mountains` | `https://placehold.co/800x500?text=Mountains` | Snow-covered mountains | Mountains in Manali |
| `https://placehold.co/250x150?text=Beach` | `https://placehold.co/800x500?text=Beach` | Sandy beach with blue water | Beach in Goa |
| `https://placehold.co/250x150?text=Desert` | `https://placehold.co/800x500?text=Desert` | Sand dunes in a desert | Desert in Jaisalmer |

5. Add a `footer` containing a paragraph **© 2026 Travel Club** (use the HTML entity for the © symbol).

### Expected Output
![Q5 output](screenshots/q05.png)

---

## Q6. Tech Fest Registration (More Form Controls)

### Problem
Your college is organising a **Tech Fest**. Build the registration page using the **most suitable form controls** and **built-in validation**.

### Task
1. Set the page title to **Tech Fest Registration** and add a level-1 heading with the same text.
2. Add **one form** with the fields below. Every field must have a **visible, linked label** with the exact text given. Put each field on its own line.

| Label | What the field should do | Required? |
|---|---|---|
| **Participant Name** | a single-line text field | Yes |
| **Roll Number** | accepts exactly **2 capital letters followed by 4 digits** (for example `CS1024`); show `e.g. CS1024` as a hint inside the field | Yes |
| **Number of Tickets** | accepts only numbers from **1** to **5**, starting at **1** | Yes |
| **Preferred Time** | lets the user pick a **time** between **09:00** and **17:00** | No |
| **College** | a text field that **suggests** IIT Delhi, NIT Trichy and BITS Pilani while typing, but still allows any other name | No |
| **Interest Level** | a **slider** from **1** to **10**, starting at **5** | No |
| **Comments** | a multi-line text area showing **3 rows** | No |

3. Add a drop-down labelled **Event**. Its first option is a placeholder **-- Select an event --** with an **empty value**. The remaining options are grouped under two **option-group headings**:
   * **Technical**: Hackathon, Coding Contest
   * **Cultural**: Dance, Music

   Choosing an event is **required**.
4. Group two options, **Veg** and **Non-Veg**, with the caption **Food Preference**, using the element meant for grouping related controls. Only **one** can be chosen and choosing one is **required**.
5. End the form with a **Book Now** button that submits the form and a **Start Over** button that resets it.

> Field order: Participant Name, Roll Number, Number of Tickets, Preferred Time, Event, College, Interest Level, Food Preference, Comments.

### Expected Output
![Q6 output](screenshots/q06.png)
