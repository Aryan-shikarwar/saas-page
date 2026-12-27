# Rise Academy — Education Landing Page

Rise Academy is a landing-page project for a tuition or coaching centre moving from an offline-first model towards online learning. It presents the academy, its courses, the reasons to learn online, and ways for prospective students or parents to get in touch.

![Rise Academy preview](https://github.com/user-attachments/assets/839e2822-b82c-4d72-8a85-b52a598d59d4)

## Page sections

The page is organised around the information a student or parent would look for:

- **Hero:** Introduces the academy and provides the main call to action.
- **About:** Gives visitors context about the academy.
- **Courses:** Presents the available learning options.
- **Achievements and testimonials:** Adds supporting information and student feedback.
- **Benefits:** Explains the online-learning offering.
- **Contact:** Provides a way to make an enquiry.

GSAP is used for motion and scroll-based presentation. The project also includes responsive layout and carousel-related dependencies.

## Tech stack

- React 18
- React Router
- GSAP
- Sass
- React Slick and Slick Carousel
- Locomotive Scroll
- Create React App (`react-scripts`)

## Run locally

You will need Node.js and npm.

```bash
git clone https://github.com/Aryan-shikarwar/saas-page.git
cd saas-page
npm install
npm start
```

The development server opens at [http://localhost:3000](http://localhost:3000).

## Available scripts

```bash
npm start
npm run build
npm test
```

- `npm start` starts the local development server.
- `npm run build` creates an optimised production build.
- `npm test` runs the project's test runner.

## Project structure

```text
src/
  components/   Page sections and shared interface components
  hooks/        Reusable React hooks
  img/          Image assets
  utils/        Shared utility code
  index.js      React application entry point
public/         Static files and HTML template
```

## License

A license file is not currently included in this repository. Confirm the rights to the inherited source, imagery, fonts, and other assets before redistributing or reusing them.
