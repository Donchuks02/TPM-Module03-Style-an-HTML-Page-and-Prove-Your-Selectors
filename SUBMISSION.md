# Assignment 3.1 Submission

- **Name:** Chukwwudi David Okoro
- **Assignment Number:** 3.1 — Style an HTML Page and Prove Your Selectors
- **GitHub Repo URL:** https://github.com/Donchuks02/TPM-Module03-Style-an-HTML-Page-and-Prove-Your-Selectors
- **Live Preview URL:** https://tpm3.netlify.app/
- **Platform:** X
- **Direct X Post URL:** https://x.com/Chuks_D_O/status/2133196782196658445?a=JCQriMKVTcrv9n39Sb4&s=20

---

## What I built
I took my HTML page from Module 02 and connected an external `style.css` file to style the entire layout—covering the background, typography, spacing, lists, images, and buttons. I also built out a clean product section featuring three items (Laptop, Keyboard, and Mouse), highlighted one as the featured product, and added a disabled button state without cluttering the HTML with extra classes.

## What I learned
- How to use CSS combinators like descendant and child selectors to target nested elements cleanly instead of adding unnecessary classes to every tag.
- How pseudo-classes (`:hover`, `:disabled`, `:first-child`, `:last-child`) and pseudo-elements (`::first-letter`) let me style elements based on their state or position automatically.
- How CSS specificity works in practice—especially making sure specific states like a featured product or a disabled button override general button styles properly.

## Biggest problem and how I fixed it
At first, my general button `:hover` style was still triggering on the disabled button, which made it look clickable even though it had the `disabled` attribute. I fixed this by writing a specific `:disabled` selector after my base button rules (or using `:not(:disabled):hover`) and setting `cursor: not-allowed` with muted colors so the disabled state stays obvious.



## Evidences
- **Before Screenshot (Unstyled HTML):** ![before html only image](./images/before.png)
- **After Screenshot (Styled CSS):** ![after html only image](./images/after.png)
- **CSS Diner Completion Proof:** ![CSS Diner image completion](./images/CSS-Diner.png)
- **Selector Explanations:** See [`ANSWERS.md`](./ANSWERS.md) in this repository.