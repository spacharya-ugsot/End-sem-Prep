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

---

## Q7. Article Card (Box Model & Display Types)

### Problem
Create an **article card** with tags and a button. Use the **box model** and **display types** to control the size and layout. Do **not** use Flexbox or Grid.

### Part 1: HTML
Set the page title to **Article Card**. Add a `div` with the class `card` containing, in this order:
1. a level-2 heading **Learning CSS**
2. a paragraph **CSS controls how every element on a web page looks.**
3. three `span` elements with the class `tag`: **HTML**, **CSS**, **Design**
4. a paragraph with the class `draft`: **Draft: not published yet**
5. a paragraph with the class `secret`: **Admin note**
6. a link (to `#`) with the class `read-more`: **Read More**

### Part 2: CSS
1. **Sizing:** using the **universal selector**, make sure padding and borders **never make any element bigger** than the width or height it was given.
2. **Page:** give the `body` the background colour `#F3F4F6`.
3. **Card:** `400px` wide (this must be its **total** visible width, including border), **24px** padding, a **4px solid** `#1F2937` border, a white background, **40px** margin on top and bottom and **centred horizontally**.
4. **Tags:** must stay **side by side on the same line** but still accept vertical padding and margin like a box. Give them **6px** padding top/bottom and **12px** left/right, **8px** space on the right, background `#E0E7FF` and a border radius of `12px`.
5. **Draft:** must be **invisible but still keep its space** on the page.
6. **Secret:** must be **completely hidden** and take **no space**.
7. **Read More:** must behave as a **block** on its own line, **150px** wide, **10px** padding, centred text, background `#2563EB`, white text and **no underline**.

### Expected Output
*(Notice the empty gap above the button: that is the invisible `.draft` paragraph. The `.secret` paragraph leaves no gap.)*

![Q7 output](screenshots/q07.png)

---

## Q8. Product Card with Badges (position: relative & absolute)

### Problem
An online store shows each product in a card. A **SALE** badge sits on the **top-left** corner of the image and a **heart** icon sits on the **top-right**. Place them using **positioning**.

### Part 1: HTML
Set the page title to **Product Card**. Add a `div` with the class `product-card` containing, in this order:
1. an image with the source `https://placehold.co/260x160?text=Headphones` and the alt text **Wireless headphones**
2. a level-3 heading **Wireless Headphones**
3. a paragraph with the class `price`: **Rs. 1,999**
4. a `span` with the class `badge`: **SALE**
5. a `span` with the class `wishlist` containing the heart symbol `&#9829;`

### Part 2: CSS
1. **Card:** make `.product-card` the **reference point** for its absolutely positioned children. It is **280px** wide **in total** (padding included), with **10px** padding, **30px** margin and a `1px solid #D1D5DB` border. Make the image inside the card a **block** element.
2. **Badge:** take `.badge` **out of the normal flow** and place it **20px** from the **top** and **20px** from the **left** of the card. Padding `4px 10px`, background `#DC2626`, white text.
3. **Wishlist:** take `.wishlist` **out of the normal flow** and place it **20px** from the **top** and **20px** from the **right** of the card. Colour `#DC2626`, font size `24px`.
4. **Price:** move `.price` **20px to the right of its normal position**, **without** taking it out of the normal flow. Colour `#16A34A`, bold.

### Expected Output
![Q8 output](screenshots/q08.png)

---

## Q9. Blog with Fixed Header & Help Button (position: fixed)

### Problem
A blog page has a **header that stays at the top** and a round **Help** button that stays in the **bottom-right corner**, even when the user scrolls down a long page.

### Part 1: HTML
Set the page title to **My Blog**. Inside the body add:
1. a `header` with the class `site-header` and the text **My Blog**
2. a `main` element containing **six** posts. Each post is a level-2 heading (**Post 1** … **Post 6**) followed by a paragraph of any long text, so that the page **scrolls**.
3. a `button` with the class `help-btn` and the text **Help**

### Part 2: CSS
1. Make padding and borders **never** increase an element's size.
2. **Body:** remove its default margin.
3. **Header:** must **stay fixed at the top-left** of the browser window while scrolling and stretch across the **full width**. Height `60px`, **20px** padding left and right, text **vertically centred** using `line-height`, background `#111827`, white text, font size `22px`.
4. **Content:** because the fixed header no longer takes space, the first post would hide behind it. Add **60px** of **padding at the top of the body** to fix this. Give `main` **20px** padding left and right.
5. **Help button:** must **stay fixed 20px from the bottom and 20px from the right** of the window. It is a **60px × 60px circle**, background `#F59E0B`, white text and **no border**.

### Expected Output
**At the top of the page:**

![Q9 output at top](screenshots/q09-top.png)

**After scrolling down:** the header and the Help button have not moved.

![Q9 output after scrolling](screenshots/q09-scrolled.png)
