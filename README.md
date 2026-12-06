# Computer Foundations Landing Page

A simple, modern single-page website for Computer Foundations — practical computer skills instruction for kids, adults, and schools.

## Files
- `index.html` — The full landing page
- `imagine_images/` — Logo and supporting images

## Deploying to GitHub Pages

1. Create a new GitHub repository (public).
2. Upload all files from this folder (including the `imagine_images` folder) to the repository root.
3. Go to **Settings → Pages**.
4. Under "Build and deployment", select **Deploy from a branch**.
5. Choose the `main` (or `master`) branch and `/ (root)` folder.
6. Save. Your site will be live at `https://yourusername.github.io/repository-name/`.

## Form Setup
The contact form uses [Formspree](https://formspree.io) (free tier available).

1. Sign up at formspree.io
2. Create a new form and copy your form ID
3. In `index.html`, replace `YOUR_FORM_ID` in the form action with your actual Formspree form ID.

Alternatively, you can replace the form with a simple `mailto:` link or a Google Form embed.

## Customization
- Change the business name by editing the text in `index.html`
- Update colors in the `:root` CSS variables at the top of the `<style>` block
- Add your contact email or phone number in the footer or form section

## Notes
- Fully responsive
- No build step required
- Works on GitHub Pages out of the box
