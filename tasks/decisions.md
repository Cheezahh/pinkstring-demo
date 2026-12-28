# Architecture Decisions — Pinkstring demo

- **2026-12-26:** The demo has its own public repo, so it can be hosted for free on GitHub Pages with nothing private beside it.
- **2026-12-26:** Pages serves only `/docs`, so these notes aren't part of the site.
- **2026-12-26:** The page asks search engines not to list it, because the shop isn't real.
- **2026-12-27:** The bottom bar is hidden with CSS while a typing field has focus on touch screens, so the iOS keyboard can't push it over the form.
- **2026-12-27:** On the bake list the side panel follows the chosen day, unless someone opened an order or closed the panel.
- **2026-12-27:** New colours, "blueberry and butter". The saturated pink background, dark outlines and red brand colour were hard on the eyes, and the red competed with the "Late" warnings. Red now only marks things that need attention.
- **2026-12-27:** The logo and favicon are a P with a slice of bread. One font, Figtree.
- **2026-12-27:** The background gradient sits on a fixed layer, because `background-attachment:fixed` stutters on iOS.
- **2026-12-27:** Customers, wholesale customers and bakers each get a page in the same file, reached by the "See it as" links.
- **2026-12-27:** Orders from the order pages wait until the shop accepts them. Until then they count nowhere, so nobody bakes a mistake. A turned down order stays on Today with its phone number, and counts nowhere.
- **2026-12-27:** Sign-in, "Remember me", private wholesale links and the baker PIN are only acted out here, in memory. The working product needs real checks on a server: who may see or change what, limits on PIN tries, and checking every order again, including the cut-off time.
- **2026-12-27:** Allergies have their own field on every order form, and bakers see them in a red box with every kitchen note right under it. Guessing allergies from notes by keyword was tried and dropped: it missed real ones and made the box look complete.
- **2026-12-27:** Controls use `touch-action:manipulation`, meant to stop double tapping them from zooming on iPhones (still to check on a real one). The whole page gets it for half a second after a press, because a redraw can put plain content under the second tap. Zoom isn't switched off in the viewport tag, because people who need larger text rely on pinching.
