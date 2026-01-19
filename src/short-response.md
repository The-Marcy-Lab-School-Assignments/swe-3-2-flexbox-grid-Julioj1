# Short Response Questions

Answer the following questions in 2-4 sentences each. Be specific and use vocabulary from the lessons.

## Question 1: Flexbox Basics

What is the difference between a **flex container** and a **flex item**? How do you make an element a flex container?

**Your Answer:** A flex container is the parent element that has Flexbox enabled, and it controls the layout and alignment of its direct children. The child elements inside it are called flex items, and they are automatically laid out along the main and cross axes. An element becomes a flex container when you apply display: flex (or display: inline-flex) to it. Flex items then respond to properties like justify-content, align-items, and flex.

## Question 2: Main Axis vs Cross Axis

In Flexbox, what is the **main axis** and what is the **cross axis**? How do `justify-content` and `align-items` work with these axes?

**Your Answer:** In Flexbox, the main axis is the primary direction in which flex items are laid out, and it is determined by the flex-direction property (row by default). The cross axis runs perpendicular to the main axis. justify-content controls spacing and alignment along the main axis, while align-items controls alignment along the cross axis.

## Question 3: Flexbox vs Grid

When would you use **Flexbox** vs **CSS Grid**? Give an example of a layout that would be better suited for each.

**Your Answer:** You would use Flexbox when you need to arrange items in one direction—either a row or a column—and control alignment and spacing along a single axis, such as a navigation bar or a row of buttons. CSS Grid is better for two-dimensional layouts where you need to control both rows and columns at the same time, like a product gallery or a page layout with a sidebar and main content area. Flexbox is ideal for small, linear layouts, while Grid is designed for larger, structured layouts.

## Question 4: The `fr` Unit

What does the `fr` unit do in CSS Grid? Explain what `grid-template-columns: 1fr 2fr 1fr` would create.

**Your Answer:** The fr unit in CSS Grid represents a fraction of the available free space in the grid container. It allows columns or rows to size themselves proportionally instead of using fixed values.
grid-template-columns: 1fr 2fr 1fr creates three columns where the middle column takes up twice as much space as the first and third columns, which each take up one fraction of the space.

## Question 5: Media Queries

What is a **media query** and why are they important for **responsive web design**? Write an example of a media query that applies styles for screens 768px and wider.

**Your Answer:** A media query is a CSS feature that allows you to apply styles based on the characteristics of a user’s device, such as screen width, height, or orientation. Media queries are important for responsive web design because they let a layout adapt to different screen sizes, ensuring websites are usable and visually appealing on phones, tablets, and desktops.

## Question 6: Mobile-First Design

What does **mobile-first design** mean? What are the benefits of taking a mobile-first approach versus a desktop-first approach?

**Your Answer:** Mobile-first design means designing and styling a website for small screens first, then progressively enhancing the layout for larger screens using media queries. The benefits include better performance on mobile devices, a stronger focus on essential content, and easier scaling to tablets and desktops. Compared to a desktop-first approach, mobile-first helps avoid cluttered layouts and ensures accessibility for the majority of users who browse on mobile devices.
