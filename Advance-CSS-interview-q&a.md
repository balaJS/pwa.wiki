### Crucial Topics in CSS and Their Weightage

1. **Selectors and Specificity (15%)**
2. **Layout Techniques (20%)**
3. **Flexbox and Grid (20%)**
4. **Responsive Design (15%)**
5. **CSS Preprocessors (10%)**
6. **Animations and Transitions (10%)**
7. **Browser Compatibility and Vendor Prefixes (5%)**
8. **Performance Optimization (5%)**

Next, I'll provide the questions and answers for each topic.

### 1. Selectors and Specificity (15%)

#### Questions and Answers

1. **Q:** Explain the difference between class selectors and ID selectors.  
   **A:** Class selectors are denoted with a period (.) and can be applied to multiple elements, making them versatile for styling. ID selectors are denoted with a hash (#) and should be unique to a single element on the page, offering a higher specificity level than class selectors.

2. **Q:** ****What is the CSS specificity hierarchy?****  
   **A:** The CSS specificity hierarchy is inline styles > ID selectors > class selectors, attributes selectors, and pseudo-classes > type selectors and pseudo-elements. Specificity is calculated based on these levels, determining which styles are applied when multiple rules target the same element.

3. **Q:** How can you override a CSS rule?  
   **A:** To override a CSS rule, you can use a selector with higher specificity, use the `!important` flag (though it's generally discouraged due to its potential to create maintainability issues), or ensure the overriding rule appears later in the stylesheet if both rules have the same specificity.

### 2. Layout Techniques (20%)

#### Questions and Answers

1. **Q:** What is the difference between `block` and `inline` elements?  
   **A:** Block elements take up the full width available and start on a new line (e.g., `<div>`, `<p>`), while inline elements only take up as much width as necessary and do not start on a new line (e.g., `<span>`, `<a>`).

2. **Q:** Describe the Box Model in CSS.  
   **A:** The Box Model consists of the content, padding, border, and margin. Content is the innermost part, padding surrounds the content, the border surrounds the padding, and the margin is the outermost layer, creating space outside the border.

3. **Q:** What is the difference between `absolute`, `relative`, `fixed`, and `sticky` positioning?  
   **A:** `absolute` positions an element relative to its nearest positioned ancestor, `relative` positions an element relative to its normal position, `fixed` positions an element relative to the viewport, and `sticky` toggles between relative and fixed positioning depending on the scroll position.

### 3. Flexbox and Grid (20%)

#### Questions and Answers

1. **Q:** **What is the main purpose of Flexbox in CSS?**  
   **A:** Flexbox is designed to provide a more efficient way to layout, align, and distribute space among items in a container, even when their size is unknown or dynamic. It allows for responsive design and vertical centering.

2. **Q:** How do you center an element using Flexbox?  
   **A:** To center an element using Flexbox, set the container's display to `flex`, and use `justify-content: center` and `align-items: center` to center the content both horizontally and vertically.

3. **Q:** **What is the difference between `grid-template-areas` and `grid-template-rows/columns` in CSS Grid?**  
   **A:** `grid-template-areas` allows you to define named grid areas that you can place items into by name, creating a visual layout template. `grid-template-rows` and `grid-template-columns` specify the sizes of the rows and columns directly, defining the structure of the grid without named areas.

### 4. Responsive Design (15%)

#### Questions and Answers

1. **Q:** What is a media query in CSS?  
   **A:** A media query is a CSS technique used to apply styles based on the result of one or more media features such as screen size, resolution, orientation, etc. They are key to implementing responsive design.

2. **Q:** **How can you create a responsive layout with CSS?**  
   **A:** You can create a responsive layout using relative units like percentages, `em`, `rem`, and viewport units (`vw`, `vh`), along with media queries to adjust styles based on different screen sizes and devices.

3. **Q:** **What is the difference between `min-width` and `max-width` in media queries?**  
   **A:** `min-width` applies the styles if the viewport width is greater than or equal to the specified value, making it ideal for mobile-first design. `max-width` applies the styles if the viewport width is less than or equal to the specified value, often used for desktop-first design.

### 5. CSS Preprocessors (10%)

#### Questions and Answers

1. **Q:** **What are CSS preprocessors and name a few?**  
   **A:** CSS preprocessors extend CSS with features like variables, nesting, and functions. Common preprocessors include Sass, LESS, and Stylus. They compile into standard CSS before deployment.

2. **Q:** How do variables work in a CSS preprocessor like Sass?  
   **A:** In Sass, variables are defined using the `$` symbol and can store values like colors, fonts, or any CSS value. They allow for easier maintenance and reuse of values throughout the stylesheet.

3. **Q:** What is nesting in CSS preprocessors?  
   **A:** Nesting in preprocessors allows you to nest CSS selectors in a way that follows the same visual hierarchy of the HTML, making the code more readable and organized. For example:
   ```scss
   .nav {
     ul {
       margin: 0;
     }
     li {
       list-style: none;
     }
   }
   ```

### 6. Animations and Transitions (10%)

#### Questions and Answers

1. **Q:** **What is the difference between CSS transitions and animations?**  
   **A:** Transitions provide a way to change property values smoothly (from one state to another) over a specified duration. Animations allow more complex sequences of changes with keyframes, enabling multiple stages and properties to change over time.

2. **Q:** How do you create a simple CSS transition?  
   **A:** To create a simple CSS transition, use the `transition` property on an element. For example:
   ```css
   .box {
     transition: transform 0.3s ease;
   }
   .box:hover {
     transform: scale(1.1);
   }
   ```

3. **Q:** What are keyframes in CSS animations?  
   **A:** Keyframes define the intermediate steps in a CSS animation sequence. They allow you to create smooth animations by specifying the styles at various points during the animation. For example:
   ```css
   @keyframes slide {
     from {
       transform: translateX(0);
     }
     to {
       transform: translateX(100px);
     }
   }
   .box {
     animation: slide 2s infinite;
   }
   ```

### 7. Browser Compatibility and Vendor Prefixes (5%)

#### Questions and Answers

1. **Q:** What are vendor prefixes and why are they used?  
   **A:** Vendor prefixes are used by browser vendors to add support for new CSS features before they are standardized. Common prefixes include `-webkit-` (Chrome, Safari), `-moz-` (Firefox), `-ms-` (Internet Explorer), and `-o-` (Opera).

2. **Q:** How can you ensure your CSS is compatible across different browsers?  
   **A:** To ensure CSS compatibility, use a combination of feature detection (e.g., Modernizr), fallback properties, and vendor prefixes. Additionally, testing across multiple browsers and versions is essential.

3. **Q:** **What is a CSS reset and why is it important?**  
   **A:** A CSS reset is a collection of styles designed to normalize default browser styles, ensuring a consistent starting point across different browsers. It helps mitigate browser inconsistencies in styling.

### 8. Performance Optimization (5%)

#### Questions and Answers

1. **Q:** **How can you improve CSS performance on a webpage?**  
   **A:** To improve CSS performance, minimize and compress CSS files, use CSS shorthand properties, avoid excessive use of complex selectors, leverage browser caching, and load CSS files asynchronously if possible.

2. **Q:** What is the critical rendering path and how does CSS affect it?  
   **A:** The critical rendering path is the sequence of steps the browser takes to render a page. CSS affects it by blocking the rendering process until CSS files are downloaded, parsed, and applied. Optimizing CSS delivery can reduce render-blocking times and improve page load performance.

3. **Q:** What are some techniques to reduce render-blocking CSS?  
   **A:** Techniques to reduce render-blocking CSS include inlining critical CSS for above-the-fold content, deferring non-critical CSS, and using media attributes on `link` tags to load CSS conditionally based on device capabilities.