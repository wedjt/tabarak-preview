Tabarak Press - static copy of tabarakpress.com
===============================================

Pages
  English at the root, Arabic in /ar/, same URL paths in both languages.

  index.html                        Home                 (live: /)
  about/index.html                  About                (live: /about/)
  gallery/index.html                Gallery              (live: /gallery/)
  news/index.html                   Latest News          (live: /news/)
  news/page/2/index.html            Latest News, page 2  (live: /news/page/2/)
  contact/index.html                Contact              (live: /contact/)
  category/<name>/index.html        Category archives    (cameras, explore, portrait)
  author/6c63c1b2fef5c0bf/          Author archive
  2021/<slug>/index.html            The eight blog posts
  404.html                          Unknown URLs go to the home page
  robots.txt, sitemap.xml, rtl.css

  Arabic copies of every one of those pages sit under /ar/ with the same paths.
  Every page has a language switch in the header that opens the same page in
  the other language.

Everything is self-contained: CSS, JavaScript, images and fonts are in
wp-content/ and wp-includes/ inside this folder. There is no WordPress, no PHP
and no database. Upload the contents of this folder straight into public_html
so index.html sits at the web root.

The contact form
  The form posts to Formspree. The one line that matters is the action
  attribute of the form tag in contact/index.html, and the same line in
  ar/contact/index.html:

      <form id="contact-form" class="contact-form" method="post"
            action="https://formspree.io/f/xjyrreae" accept-charset="UTF-8">

  To change where submissions go, change the destination in the Formspree
  dashboard (Formspree, form "Tabarak Press Contact", Settings, recipients);
  the endpoint in that action attribute does not change. To move to a
  different form service, change only that action URL, and update the field
  names (name, email, subject_line, message) to whatever that service expects.
  Formspree sends to a verified address only: add info@tabarakpress.com under
  Linked Emails on the Formspree account page and verify it from that inbox.

  Two hidden fields sit next to it: _subject sets the email subject, _next
  sends the visitor back to https://tabarakpress.com/contact/?sent=1 after
  sending, and _gotcha is a spam trap that must stay hidden.

Search engines
  robots.txt allows every crawler and points at sitemap.xml. The sitemap lists
  every page in both languages with hreflang alternates and x-default pointing
  at the English page, all on https://tabarakpress.com (the www host redirects
  to it). Every page carries matching canonical and hreflang link tags.

What stays third-party
  - The gallery lightbox is Modula's own JavaScript, included locally.
  - The contact page map is a Google Maps embed, and the WhatsApp button is
    the Creame widget; both need internet, as on the live site.

Fonts: the site's own local copies of Cairo, El Messiri, Tajawal and Almarai
are included, and the Arabic pages use Cairo for body text.
