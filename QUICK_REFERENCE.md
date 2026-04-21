# SEO Quick Reference

## Meta Tags Quick Copy-Paste Template

```html
<!-- CHARACTER ENCODING & VIEWPORT (Essential) -->
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<!-- PRIMARY META TAGS (Search Results) -->
<meta name="title" content="Your Page Title | Brand">
<meta name="description" content="Your page description (150-160 characters). Make it compelling!">
<meta name="keywords" content="keyword1, keyword2, keyword3, keyword4">
<meta name="author" content="Your Name">
<meta name="robots" content="index, follow">

<!-- OPEN GRAPH TAGS (Facebook, LinkedIn, etc.) -->
<meta property="og:type" content="website">
<meta property="og:url" content="https://www.yoursite.com/page">
<meta property="og:title" content="Your Page Title">
<meta property="og:description" content="Your page description">
<meta property="og:image" content="https://www.yoursite.com/og-image.jpg">
<meta property="og:image:alt" content="Image description for accessibility">
<meta property="og:site_name" content="Your Brand">
<meta property="og:locale" content="en_US">

<!-- TWITTER CARD TAGS (Twitter/X) -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:url" content="https://www.yoursite.com/page">
<meta name="twitter:title" content="Your Page Title">
<meta name="twitter:description" content="Your page description">
<meta name="twitter:image" content="https://www.yoursite.com/twitter-image.jpg">
<meta name="twitter:creator" content="@yourhandle">

<!-- CANONICAL URL (Duplicate Content) -->
<link rel="canonical" href="https://www.yoursite.com/page">

<!-- FAVICON (Branding) -->
<link rel="icon" type="image/x-icon" href="favicon.ico">
<link rel="apple-touch-icon" href="apple-touch-icon.png">

<!-- TITLE & STYLESHEET -->
<title>Your Page Title | Brand</title>
<link rel="stylesheet" href="styles.css">
```

---

## Alt Text Examples

### ❌ BAD Examples:
```html
<img src="photo.jpg" alt="photo">
<img src="graph.png" alt="image of chart">
<img src="banner.jpg" alt="">
<img src="team.jpg" alt="team photo from office">
```

### ✅ GOOD Examples:
```html
<img src="photo.jpg" alt="Sarah Johnson, Marketing Director at Digital Solutions, standing in modern office">
<img src="graph.png" alt="Monthly sales revenue chart showing 45% increase from January to March 2024">
<img src="banner.jpg" alt="Decorative banner with company logo" alt="">
<img src="team.jpg" alt="SEO Optimize team collaborating at desk with laptops and analytics dashboards">
```

---

## Semantic HTML Quick Reference

```html
<!-- Page Structure -->
<header>                <!-- Top of page, logo, nav -->
  <nav>                 <!-- Navigation menu -->
    <ul>
      <li><a href="/">Home</a></li>
    </ul>
  </nav>
</header>

<main>                  <!-- Main content area -->
  
  <!-- Blog Post or Article -->
  <article>
    <h1>Article Title</h1>
    <time datetime="2024-01-15">January 15, 2024</time>
    <p>Article content...</p>
  </article>

  <!-- Grouped Related Content -->
  <section id="services">
    <h2>Our Services</h2>
    <article>
      <h3>Service 1</h3>
      <p>Description...</p>
    </article>
  </section>

  <!-- Related/Supplementary Content -->
  <aside>
    <h3>Related Posts</h3>
    <ul>
      <li><a href="#">Post 1</a></li>
      <li><a href="#">Post 2</a></li>
    </ul>
  </aside>

</main>

<footer>                 <!-- Page footer -->
  <p>&copy; 2024 Your Company</p>
  <nav>
    <ul>
      <li><a href="/privacy">Privacy</a></li>
      <li><a href="/terms">Terms</a></li>
    </ul>
  </nav>
</footer>
```

---

## SEO Meta Tags Comparison

| Tag | Location | Example | Priority |
|-----|----------|---------|----------|
| `charset` | Head (first) | `<meta charset="UTF-8">` | 🔴 CRITICAL |
| `viewport` | Head | `<meta name="viewport" content="width=device-width">` | 🔴 CRITICAL |
| `title` | Head | `<title>Page Title</title>` | 🔴 CRITICAL |
| `description` | Head | `<meta name="description" content="...">` | 🟠 HIGH |
| `robots` | Head | `<meta name="robots" content="index, follow">` | 🟡 MEDIUM |
| `og:title` | Head | `<meta property="og:title" content="...">` | 🟡 MEDIUM |
| `og:description` | Head | `<meta property="og:description" content="...">` | 🟡 MEDIUM |
| `og:image` | Head | `<meta property="og:image" content="...">` | 🟡 MEDIUM |
| `twitter:card` | Head | `<meta name="twitter:card" content="...">` | 🟢 LOW |
| `canonical` | Head | `<link rel="canonical" href="...">` | 🟡 MEDIUM |

---

## Image Optimization

### Image Formats for Web:
- **JPEG**: Photos and complex images (60-80 quality)
- **PNG**: Graphics and images with transparency
- **WebP**: Modern format (smaller file size, good quality)
- **SVG**: Icons and logos (scalable, small file size)

### Image Size Guidelines:
- **OG Image**: 1200×630px (16:9 ratio)
- **Twitter Image**: 1200×630px (2:1 ratio preferred)
- **Hero Image**: 1920×1080px or larger
- **Thumbnail**: 300×300px minimum
- **File Size**: Compress to < 100KB for web images

### Image Optimization Tools:
- TinyPNG / TinyJPG
- ImageOptim
- FileOptimizer
- Online converters to WebP

---

## Robots.txt Template

```
User-agent: *
Allow: /
Disallow: /admin/
Disallow: /private/
Disallow: /tmp/

# Crawl delay (milliseconds)
Crawl-delay: 1

# Sitemap location
Sitemap: https://www.yoursite.com/sitemap.xml
```

---

## Common SEO Mistakes to Avoid

### ❌ DON'T:

1. **Keyword Stuffing**
   - ❌ `"Buy shoes, best shoes, cheap shoes, women's shoes, men's shoes"`
   - ✅ `"Shop our collection of affordable, high-quality footwear for men and women"`

2. **Duplicate Content**
   - ❌ Same content on multiple URLs
   - ✅ Use canonical tags to indicate preferred URL

3. **Missing Meta Descriptions**
   - ❌ No description tag
   - ✅ Unique 150-160 char description per page

4. **Non-Descriptive Anchor Text**
   - ❌ `<a href="/page">"Click here"</a>`
   - ✅ `<a href="/page">"Learn about our SEO services"</a>`

5. **Slow Page Speed**
   - ❌ Pages taking > 3 seconds to load
   - ✅ Optimize images, minify CSS/JS, use CDN

6. **Not Mobile Responsive**
   - ❌ Desktop-only design
   - ✅ Mobile-first responsive design

7. **Missing Alt Text**
   - ❌ `<img src="photo.jpg">`
   - ✅ `<img src="photo.jpg" alt="Descriptive alt text">`

8. **Multiple H1 Tags**
   - ❌ `<h1>Title</h1>... <h1>Another Title</h1>`
   - ✅ Only one H1 per page

9. **Broken Links**
   - ❌ Links to 404 pages
   - ✅ Regular link audits and 301 redirects

10. **No Schema Markup**
    - ❌ Plain HTML without structured data
    - ✅ Add JSON-LD schema markup

---

## Testing Checklist

### Before Publishing:

- [ ] Page title is unique and compelling (50-60 chars)
- [ ] Meta description is unique (150-160 chars)
- [ ] All images have descriptive alt text
- [ ] Links are descriptive (not "click here")
- [ ] Page is mobile responsive
- [ ] Page loads in < 3 seconds
- [ ] No broken links or 404 errors
- [ ] Proper heading hierarchy
- [ ] Schema markup is valid
- [ ] OG tags are set correctly

### Tools to Test:

1. **Google Search Console**: Indexing and search performance
2. **PageSpeed Insights**: Performance metrics
3. **Mobile-Friendly Test**: Mobile responsiveness
4. **Schema.org Validator**: Structured data validation
5. **Lighthouse**: Comprehensive audit
6. **W3C HTML Validator**: HTML compliance
7. **WAVE**: Accessibility compliance

---

## Useful Keywords for Meta Tags

### For Tech Company:
`software development, web development, mobile apps, cloud services, IT solutions, digital transformation, custom software, consulting`

### For E-commerce:
`online shopping, best prices, fast shipping, quality products, customer reviews, secure checkout, exclusive deals, new arrivals`

### For Blog:
`latest news, tips and tricks, how-to guides, industry insights, expert advice, case studies, best practices, tutorials`

### For Services:
`professional services, experienced team, quality work, customer satisfaction, affordable pricing, consulting, support, solutions`

---

## Monthly SEO Audit Checklist

- [ ] Check ranking positions for target keywords
- [ ] Review Google Search Console data
- [ ] Audit broken links
- [ ] Update outdated content
- [ ] Check page speed metrics
- [ ] Review mobile performance
- [ ] Validate all schema markup
- [ ] Check competitor rankings
- [ ] Update sitemap.xml
- [ ] Verify all meta tags are unique
- [ ] Test OG tags on social media
- [ ] Review analytics for top-performing pages

---

**Remember**: Quality content beats optimization tricks every time!
