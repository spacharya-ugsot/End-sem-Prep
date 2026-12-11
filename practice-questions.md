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

---

## Q10. Stacked Cards (z-index)

### Problem
Three overlapping cards **A**, **B** and **C** are written in that order in the HTML. By default, the last one (C) would appear **on top**. Use **`z-index`** to **reverse** the stacking order **without changing the HTML**.

### Part 1: HTML
Set the page title to **Stacked Cards**. Add a `div` with the class `stage` containing three `div` elements, in this order. Each has the class `card` plus its own class:

| Classes | Text |
|---|---|
| `card card-a` | A |
| `card card-b` | B |
| `card card-c` | C |

### Part 2: CSS
1. **Stage:** make it the **reference point** for the cards. `400px` wide, `320px` tall, `30px` margin, `2px dashed #9CA3AF` border.
2. **Cards (`.card`):** take them **out of the normal flow**. Each is **150px × 150px in total** (padding included), white text, font size `32px`. Show the letter in the **bottom-right corner** using `padding: 100px 12px 0 0` and **right-aligned** text.
3. **Positions and colours:**

| Card | top | left | Background |
|---|---|---|---|
| `.card-a` | 20px | 20px | `blue` |
| `.card-b` | 80px | 100px | `green` |
| `.card-c` | 140px | 180px | `red` |

4. **Stacking:** **A** must be on **top**, **B** in the **middle** and **C** at the **bottom**.
5. **Hover:** while the mouse is over **C**, it must jump to the **very front** (above A and B).

### Expected Output
![Q10 output](screenshots/q10.png)

---

## Q11. Chat Message Bar (Flexbox: justify-content & align-items)

### Problem
You are building the **message bar** at the bottom of a chat app. It has three parts side by side: an **avatar** at the **left edge**, a **Send** button at the **right edge** and a **message box** in between, with **equal space** on both sides of the message box. All three parts are **centred vertically** in the bar. Build it with **Flexbox**.

### Part 1: HTML
Set the page title to **Chat Bar**. Add a `div` with the class `chat-bar` containing three `div` elements, in this order:

| Class | Text |
|---|---|
| `avatar` | A |
| `message-box` | Type a message... |
| `send-btn` | Send |

### Part 2: The bar (`.chat-bar`)
* Lay out the three parts **in a row** using Flexbox (set the direction explicitly).
* Place the first part at the **left edge** and the last part at the **right edge**, with the free space shared **equally between** the parts.
* **Centre** the parts **vertically** inside the bar.
* Width `760px`, height `70px`, **12px** padding left and right, background `#E5E7EB`.

### Part 3: The parts
* `.avatar`: a **50px circle**, background `#7C3AED`, white text centred horizontally and vertically (use `line-height`).
* `.message-box`: `560px` wide and `40px` tall, padding `0 16px`, `line-height` `40px`, white background, border radius `20px`, text colour `#6B7280`.
* `.send-btn`: `90px` wide and `40px` tall, centred text (use `line-height` for vertical centring), background `#10B981`, white text, border radius `20px`.

### Expected Output
![Q11 output](screenshots/q11.png)

---

## Q12. Course Cards that Wrap (flex-wrap, justify-content, flex-direction)

### Problem
Show five **course cards** side by side. When there is no more space in a row, the remaining cards must **move to the next line** and be **centred**. Inside each card, the course name sits at the **top** and the price at the **bottom**.

### Part 1: HTML
Set the page title to **Our Courses**. Add a `section` with the class `course-list` containing five `div` elements with the class `course-card`. Each card has a level-3 heading (the course name) and a paragraph with the class `price`:

| Course | Price |
|---|---|
| HTML Basics | Free |
| CSS Mastery | Rs. 499 |
| JavaScript | Rs. 999 |
| React | Rs. 1,499 |
| Node.js | Rs. 1,299 |

### Part 2: CSS
1. Make padding and borders **never** increase an element's size.
2. **`.course-list`:**
   * a **flex** container that places items **in a row**
   * items **wrap onto new lines** when they do not fit
   * items are **centred horizontally** on every line
   * **20px** gap between cards and **20px** padding
3. **`.course-card`:**
   * `220px` wide and `140px` tall, `16px` padding, `1px solid #D1D5DB` border, `8px` border radius
   * make each card **itself a flex container** that stacks its content **vertically (top to bottom)**, with the heading pushed to the **top** and the price pushed to the **bottom** (all free space **between** them)
4. Remove the default margin of the heading and paragraph inside the cards.
5. `.price`: colour `#2563EB`, bold.

### Expected Output
*(At about 800px wide: 3 cards in the first row, 2 centred cards in the second.)*

![Q12 output](screenshots/q12.png)

---

## Q13. Responsive Pricing Plans (Flexbox + Media Query)

### Problem
Show three **pricing plans** in a row on wide screens. On tablets and phones (**768px wide or less**) the plans must **stack vertically** and be centred.

### Part 1: HTML
Set the page title to **Pricing Plans**. Add a `div` with the class `pricing` containing three `div` elements with the class `plan`. The **middle** one also has the class `featured`.

| Plan (level-2 heading) | Paragraph(s) |
|---|---|
| Basic | Rs. 199 / month |
| Pro *(featured)* | Rs. 499 / month, then a second paragraph **Most Popular** |
| Premium | Rs. 999 / month |

### Part 2: Default styles (outside any media query)
1. Make padding and borders **never** increase an element's size.
2. **`.pricing`:** a **flex** container. Distribute the plans so that the space **before, between and after** them is **equal**. **Centre** the plans **vertically** (the featured plan is taller, so the others should line up with its middle). `20px` padding, background `#F3F4F6`.
3. **`.plan`:** `200px` wide, `180px` tall, `16px` padding, centred text, white background, `2px solid #D1D5DB` border.
4. **`.featured`:** `240px` tall with border colour `#2563EB`.

### Part 3: Mobile styles
Add a media query for screens **768px wide or less** (use a **max-width** condition). Inside it:
1. `.pricing`: stack the plans **vertically**, top to bottom, with a **16px** gap.
2. `.plan`: width **90%**.

> Think about it: after you change the direction to column, which axis does `align-items: center` now control?

### Expected Output
**Wider than 768px:**

![Q13 desktop output](screenshots/q13-desktop.png)

**768px or less:**

![Q13 mobile output](screenshots/q13-mobile.png)

---

## Q14. Photo Grid with Spanning Tiles (CSS Grid)

### Problem
Build a **photo grid** of six tiles. Some tiles stretch across **two columns** or **two rows**. Use **CSS Grid** and place the tiles with **grid line numbers**.

### Part 1: HTML
Set the page title to **Photo Grid**. Add a `div` with the class `gallery` containing six `div` elements. Each has the class `item` plus its own class `item-1` … `item-6`, and shows its number (**1** … **6**) as text.

### Part 2: CSS
1. **`.gallery`:** a **grid** with **3 columns** of `200px` each and **3 rows** of `120px` each, with a **10px** gap.
2. **`.item`:** background `#6366F1`, white text, font size `28px`, padding `10px`.
3. **Placement** (use `grid-column` and `grid-row` with **line numbers**):

| Tile | Placement | Background |
|---|---|---|
| `.item-1` | spans **columns 1 – 2** of the first row | `#2563EB` |
| `.item-2` | sits in **column 3** and spans **rows 1 – 2** | `#DC2626` |
| `.item-6` | spans **columns 2 – 3** of the last row | `#16A34A` |

Tiles 3, 4 and 5 are placed automatically into the remaining cells.

### Expected Output
![Q14 output](screenshots/q14.png)

---

## Q15. Dashboard Page Layout (CSS Grid)

### Problem
Build the classic **dashboard layout**: a header across the top, a sidebar on the left, main content on the right and a footer across the bottom. The layout must fill **at least the full height** of the browser window. Use **CSS Grid**.

### Part 1: HTML
Set the page title to **Dashboard Layout**. Add a `div` with the class `page` containing, in this order: a `header` (**Header**), an `aside` (**Sidebar**), a `main` (**Main Content**) and a `footer` (**Footer**).

### Part 2: CSS
1. Remove the default margin of the `body`.
2. **`.page`:**
   * a **grid** with **2 columns**: the first is `200px`, the second takes **all remaining space** (use the `fr` unit)
   * **3 rows**: `80px`, then **all remaining space**, then `60px`
   * a **10px** gap
   * a minimum height of the **full viewport height**
3. **Placement** (use `grid-column` and `grid-row` with **line numbers**, not `grid-template-areas`):

| Element | Columns | Row | Background | Text |
|---|---|---|---|---|
| `header` | 1 – 2 (full width) | 1 | `#1E3A8A` | white |
| `aside` | 1 | 2 | `#BFDBFE` | default |
| `main` | 2 | 2 | `#F3F4F6` | default |
| `footer` | 1 – 2 (full width) | 3 | `#374151` | white |

4. Give `header`, `aside`, `main` and `footer` **16px** padding.

### Expected Output
![Q15 output](screenshots/q15.png)

---

## Q16. Hover Button & Sliding Box (Transition & Animation)

### Problem
Create a button that **smoothly** changes colour and grows when hovered, and an orange box that **keeps sliding left and right** inside a track.

### Part 1: HTML
Set the page title to **Motion Demo**. In the body, add:
1. a `button` with the class `btn` and the text **Hover Me**
2. a `div` with the class `track` containing an empty `div` with the class `box`

### Part 2: Transition (`.btn`)
1. Padding `12px 24px`, no border, border radius `6px`, background `#2563EB`, white text, font size `16px`.
2. While hovered, the background changes to `#1E40AF` and the button **scales up to 1.1 times** its size.
3. Both changes (background colour **and** transform) must happen **smoothly over 0.3 seconds** with the `ease` timing function, using **`transition`**.

### Part 3: Animation (`.track` and `.box`)
1. Give the `body` `30px` padding.
2. `.track`: `500px` wide, `80px` tall, `40px` top margin, `10px` padding, `2px solid #D1D5DB` border.
3. `.box`: `60px × 60px`, background `#F59E0B`.
4. Create a keyframe animation named **`slide`** that moves the box along the **x-axis** from `0` to `400px`, using **`transform: translateX()`** (do not animate `left` or `margin`).
5. Apply it to `.box`: duration **2s**, timing **ease-in-out**, repeating **forever**, and **reversing direction** on every other cycle (so it slides back instead of jumping back).

### Expected Output
*(The screenshot is a single frame: the orange box keeps sliding between the left and right side of the track.)*

![Q16 output](screenshots/q16.png)

---

> **Rules for Q17 – Q20 (Tailwind CSS):**
> * Load Tailwind CSS from its CDN (`https://cdn.tailwindcss.com`) in the head of the page.
> * Do **not** write any custom CSS (no style block, no `style` attribute) and do **not** write any JavaScript.
> * All sizes, spacing values and colour shades refer to Tailwind's **default scales**. Work out the correct utility class for each one yourself.

---

## Q17. Course Hero Banner (Tailwind CSS)

### Problem
Build the **hero banner** at the top of a coding bootcamp's website, using **only Tailwind CSS utility classes**.

### Task
1. Set the page title to **CodeCamp**.
2. Add a `section` with the id `hero`. Style it with:
   * an indigo background of shade **600** and white text
   * centre-aligned text
   * vertical padding of **20** and horizontal padding of **6**
3. Inside it, add:
   * an `h1` with the id `hero-title` and the text **Learn to Code in 12 Weeks**, with font size **4xl** and bold weight
   * a `p` with the id `hero-text` and the text **Live classes, real projects and mentor support.**, with a top margin of **4**, font size **lg** and indigo text of shade **100**
   * a `div` with a top margin of **8** containing two links (pointing to `#`):
4. The first link has the id `enroll-btn` and the text **Enroll Now**. Style it with:
   * a white background, indigo text of shade **600** and **semibold** weight
   * horizontal padding of **6** and vertical padding of **3**
   * **fully** rounded corners
   * an indigo background of shade **100** **only while hovered**
5. The second link has the id `syllabus-btn` and the text **View Syllabus**. Style it with:
   * a (default-width) **white** border
   * horizontal padding of **6**, vertical padding of **3**, **fully** rounded corners and a left margin of **4**
   * **only while hovered**: a white background and indigo text of shade **600**

### Expected Output
![Q17 output](screenshots/q17.png)

---

## Q18. Responsive Product Grid (Tailwind CSS)

### Problem
An online gadget store wants a **product grid** that shows **1 column on phones**, **2 columns on small screens** and **3 columns on large screens**. Build it using **only Tailwind CSS utility classes**.

### Task
1. Set the page title to **Gadget Store**.
2. Add a `div` with the id `product-grid`. Style it with:
   * a **grid** layout with **1 column** by default, **2 columns** from the **small (sm)** breakpoint and **3 columns** from the **large (lg)** breakpoint
   * a gap of **6**, padding of **8** on all sides and a gray background of shade **100**
3. Inside it, add exactly **three** `div` elements with the class `product-card`. Style each with a white background, **lg** rounded corners, a **medium (md)** shadow and **hidden overflow** (so the image corners are rounded too).
4. Each card contains:
   * an `img` that takes the **full width** of the card, has a height of **40** and **covers** its box without stretching (object-fit)
   * a `div` with padding of **4** containing:
     * an `h3` with the product name, font size **lg** and **semibold** weight
     * a `p` with the price, green text of shade **600**, bold, top margin of **1**
     * a `button` **Add to Cart**: **full width**, top margin of **4**, gray background of shade **800**, white text, vertical padding of **2**, default rounded corners, and a gray background of shade **900** **only while hovered**

| Card | Image `src` | Alt / Name | Price |
|---|---|---|---|
| 1 | `https://placehold.co/400x200?text=Smart+Watch` | Smart Watch | Rs. 2,499 |
| 2 | `https://placehold.co/400x200?text=Earbuds` | Earbuds | Rs. 1,299 |
| 3 | `https://placehold.co/400x200?text=Power+Bank` | Power Bank | Rs. 999 |

### Expected Output
**Large screens (lg and up):**

![Q18 large screen output](screenshots/q18-desktop.png)

**Small screens (sm to below lg):**

![Q18 small screen output](screenshots/q18-tablet.png)

---

## Q19. Student Login Card (Tailwind CSS)

### Problem
Build a **login card** that sits in the **exact centre** of the screen, using **only Tailwind CSS utility classes**. Input fields must show a blue **ring** when they are focused.

### Task
1. Set the page title to **Student Login**. Give the `body` a gray background of shade **100**.
2. Add a `div` with the id `login-wrapper` that is a **flex** container, centres its content **horizontally and vertically**, and has a minimum height of the **full screen**.
3. Inside it, add a `form` with the id `login-form`, styled with a white background, padding of **8**, **xl** rounded corners, a **lg** shadow and a width of **80**.
4. Inside the form, add:
   * an `h2` **Student Login** with font size **2xl**, bold weight, centred text and a bottom margin of **6**
   * a label **Username** linked to a text input with the id `username`
   * a label **Password** linked to a password input with the id `password`
   * a submit button with the id `login-button` and the text **Login**
5. Style **both labels** as **block** elements with font size **sm**, **medium** weight, gray text of shade **700** and a bottom margin of **1**.
6. Style **both inputs** with:
   * **full width**, a border with gray colour of shade **300**, **md** rounded corners
   * horizontal padding of **3** and vertical padding of **2**
   * a bottom margin of **4** (username) and **6** (password)
   * **only while focused**: no outline, a ring of width **2** and a blue ring colour of shade **500**
7. Style the button with **full width**, a green background of shade **600**, white text, vertical padding of **2**, **md** rounded corners and a green background of shade **700** **only while hovered**.

### Expected Output
![Q19 output](screenshots/q19.png)

---

## Q20. Responsive Footer (Tailwind CSS)

### Problem
Build a website **footer** whose brand name and links are **stacked** on phones but sit **side by side at opposite ends** from the **medium (md)** breakpoint upward. Use **only Tailwind CSS utility classes**.

### Task
1. Set the page title to **SkillUp Footer**.
2. Add a `footer` with the id `site-footer`, styled with a gray background of shade **900**, gray text of shade **300** and padding of **8**.
3. Inside it, add a `div` styled with:
   * a **flex** layout that stacks items **vertically** by default and places them **in a row** from the **md** breakpoint
   * from the **md** breakpoint only, items placed at **opposite ends**
   * items **centred** on the cross axis at all screen sizes, and a gap of **4**
4. Inside that `div`, add:
   * a `p` with the id `footer-brand` and the text **SkillUp**, white, font size **xl**, bold
   * a `ul` with the id `footer-links`, a **flex** layout with a gap of **6**, containing three list items, each with one link (to `#`): **Privacy**, **Terms**, **Support**. Each link turns **white only while hovered**.
5. Below the `div` (still inside the footer), add a `p` with the id `copyright` and the text **© 2026 SkillUp. All rights reserved.**, with font size **sm**, centred text, a top margin of **6**, a top padding of **4**, and a **top border** with gray colour of shade **700**.

### Expected Output
**md and wider:**

![Q20 desktop output](screenshots/q20-desktop.png)

**Below md:**

![Q20 mobile output](screenshots/q20-mobile.png)
