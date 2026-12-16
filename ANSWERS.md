### CSS Selectors Explained


* **Element selectors:** These target every single HTML tag of that exact type on the page. e.g, writing `p {}` will style every paragraph across the whole site, which is great for setting basic defaults.


* **Class selectors:** These start with a dot (like this `.featured`) and it target any element that has that specific `class` attribute. They are useful when you want to reuse the exact same style on multiple different elements without it affecting everything else.


* **ID selectors:** This start with a hash symbol (like `#header`) and target one unique element on the page that has that specific `id`.IDs shouldn't be repeated on a single html page, you only use them for specific, one-off sections.


* **Descendant selectors:** This is written with a space between two selectors (like this `.product p`), this targets an element that sits *anywhere* inside another element—whether it's one level deep or buried inside multiple containers.


* **Child selectors:** This is written with a `>` symbol (like `.product > p`), this more is strict than a descendant selector. It only target elements that are *direct* children one level immediately inside the parent, ignoring anything that is nested deeper.




* **Pseudo-class selectors:** This start with a single colon (like `:hover`, `:disabled`, or `:first-child`) and style an element based on its current state or position rather than its tag or class name—for example, changing a button's color when a user hovers their mouse over it.

