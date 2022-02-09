# Things we use

Here are all the frameworks, libraries, and other things we use in this project.

## Server-side

- [Django](https://www.djangoproject.com/)
  - The framework we use for our entire app
  - Uses Python, so future students can easily maintain this app

- [Celery](https://docs.celeryproject.org/en/latest/django/first-steps-with-django.html)
  - Library for scheduling tasks. We can use this for scheduling emails

## Client-side

- [Bootstrap](https://getbootstrap.com/)
  - Easy to use pre-made styles.
  - When making new components, use Bootstrap's styles. Bootstrap has a ton of pre-made components, and you are just wasting your time writing your own CSS.
  - Only create entirely new classes as a last resort. This should only be in the case where you add on to a style or need an entirely new component not provided by Bootstrap.
  - We can easily override Bootstrap's styles. Just wait until the website is fully functional then we can make our own styles

- [Sass](https://sass-lang.com/)
  - An extensible CSS preprocessor
  - Bootstrap uses it, so we can easily modify it's styles and color scheme.
  - All CSS is valid SCSS, so you don't even need to know how to use Sass in order to write it.
  - btw we gitignore all `*.css` files, so you have to write your styles in `.scss`

- [Petite Vue](https://github.com/vuejs/petite-vue)
  - Distribution of [Vue.js](https://vuejs.org/) made for progressive enhancement of pages, particularly for server-side rendered websites.
  - Can easily be imported with just a script tag
  - Makes implementing client side UI logic easy, so we can write less JavaScript.
  - For the love of **GOD** do **NOT** comment out the script tag that initializes this library!

- [Font Awesome](https://fontawesome.com)
  - Free to use icons we can use

