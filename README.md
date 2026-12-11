# Week-14--Final-Project-Complete-Responsive-Styled-Site
The completed, fully styled, responsive, accessible site passing every item on the Project Work Lab checklist, plus the required written reflection.


Refelection
## What I fixed and added

### Added
- **Motion:** 200ms ease-out transitions on links, the button, the skip link and cards, with the properties named and no `transition: all`. Cards lift with a `translate()` and a deeper shadow. Every hover has a matching `:focus-visible` treatment.
- **Reduced motion:** The `prefers-reduced-motion` guard sits last in the stylesheet. It also sets the lift distances to zero so nothing jumps. I tested it with the OS setting on and off.
- **Gallery carousel (Collections page):** A row of images that scrolls sideways and snaps into place. It has no autoplay, and it works by swipe and with the keyboard (Tab to it, then the arrow keys).
- **Founder photo (About page):** Added beside the intro text, using the existing hero layout, with alt text and a caption.
- **Embedded video:** A responsive 16:9 YouTube embed with a descriptive title and no autoplay permission.
- **Stylesheet organization:** Section banners and comments, and all media queries consolidated at the bottom (two `min-width` breakpoints), followed by the dark theme and the reduced-motion guard.

### Fixed
- **Contrast:** White text on the light-theme header and footer was 3.6:1. I darkened the colour to `#a85a38`, which is 5.02:1, and updated the contrast notes.
- **Sideways scrolling:** The home hero overflowed on phones and at 200% zoom because of the image's width attribute. I fixed it with `minmax(0, 1fr)`.
- **Mobile-first cards:** The card grid is now one column by default and three columns from 48rem.
- **HTML validation:** Removed a duplicate `</header>`, a stray `</section>` and `</div>`, and leftover old code after `</html>`, so the pages validate.
- **CSS mistakes:** Removed HTML that had been pasted into the stylesheet. Replaced undefined FAQ variables with my tokens. Changed `::focus-visible` to `:focus-visible` and added a missing semicolon.
- **Image path case:** The founder image filename is lowercase so it works on GitHub Pages, which is case-sensitive.

### Tested
- W3C validator on every page, keyboard-only navigation, zoom to 200%, and reduced motion on and off.
