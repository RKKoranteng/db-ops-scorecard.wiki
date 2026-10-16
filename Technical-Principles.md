## Technical Principles

When a change conflicts with these principles, the principles win.

**No backend.** The site is static HTML, CSS, and JavaScript served from GitHub Pages. Do not introduce anything that needs a server, a database, an API, user accounts, or a build service.

**Nothing leaves the browser.** Answers and scores are computed and kept on the user's device. Don't add tracking, analytics, cookies, or any network call that carries what someone answered. People assess their weak spots here; that trust is the product.

**Three files, no dependencies.** Markup lives in `index.html`, styles in `css/style.css`, and behavior in `js/app.js`. No frameworks, no preprocessors, no packages, no build step. Someone should be able to read the whole app in one sitting and understand it months later.

**Boring is fine.** The measure of a tool is whether the project is hindered without it, not whether it is popular. Before proposing a new dependency, file, or toolchain, ask what problem it solves that plain HTML, CSS, and JavaScript cannot. Small exceptions exist for repository automation (the Node changelog hook and release scripts); they are dev-only and never part of the shipped site.

**The scoring is the product.** Questions, weights, rating thresholds, and labels are deliberate positions about what reliable database operations look like. Don't change them as a side effect of other work. A scoring change gets its own commit, explains its reasoning, and appears in the changelog so users can tell why their score moved.