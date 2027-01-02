# GitHub Pages Notes

![github pages notes overview](screenshot.png)

A beginner-friendly, hands-on course for publishing and maintaining websites with GitHub Pages. It starts with a simple static site and progresses through Jekyll, custom build workflows, domains, HTTPS, security, troubleshooting, and a capstone.

## Who these notes are for

These notes are for learners who want to publish project sites, portfolios, documentation, or blogs from a GitHub repository. Basic HTML and Git familiarity are helpful, but the early lessons explain the hosting choices and workflow concepts step by step.

## What you will learn

- Understand user sites, project sites, static hosting, and Pages publishing sources.
- Publish plain HTML/CSS/JavaScript sites and build sites with Jekyll or another static-site generator.
- Create GitHub Actions workflows that build, test, and deploy a Pages artifact.
- Configure project paths, custom domains, DNS, HTTPS, themes, and 404 pages.
- Improve accessibility, performance, metadata, and maintenance practices.
- Understand static-site security, privacy, visibility, and platform limitations.

## Prerequisites

You need a GitHub account and a repository. Git and a code editor are recommended. Basic HTML/CSS knowledge helps with the site-building lessons. Never put passwords, API secrets, private keys, or other sensitive data in a static site's source or generated files.

## How to use this course

1. Study the lessons in order; each topic builds on earlier publishing and site-structure concepts.
2. Practice in a test repository before changing a site that others rely on.
3. Check the current GitHub Pages documentation for plan limits, supported build behavior, action versions, and settings because these can change.
4. Remember that Pages serves static files. Server-side code and private secrets need a separate backend or service.

All 40 lessons are complete. Each lesson includes beginner-friendly explanations, practical examples, exercises, a challenge, answers, and links to further documentation. The course progresses from first-site setup through Jekyll, custom workflows, domains, security, troubleshooting, and a complete publishing capstone.

## Lessons

- [Understand GitHub Pages and static hosting](lessons/001-understand-github-pages-and-static-hosting.md)
- [Prepare your account and repository](lessons/002-prepare-your-account-and-repository.md)
- [Choose a user site or project site](lessons/003-choose-a-user-site-or-project-site.md)
- [Understand Pages build and deployment options](lessons/004-understand-pages-build-and-deployment-options.md)
- [Publish from a branch without a custom build](lessons/005-publish-from-a-branch-without-a-custom-build.md)
- [Understand the Pages source folder and output](lessons/006-understand-the-pages-source-folder-and-output.md)
- [Set up a simple HTML, CSS, and JavaScript site](lessons/007-set-up-a-simple-html-css-javascript-site.md)
- [Organize site files and relative paths](lessons/008-organize-site-files-and-relative-paths.md)
- [Configure the site base path for project sites](lessons/009-configure-the-site-base-path-for-project-sites.md)
- [Use Jekyll with GitHub Pages](lessons/010-use-jekyll-with-github-pages.md)
- [Configure Jekyll themes and layouts](lessons/011-configure-jekyll-themes-and-layouts.md)
- [Write posts, pages, and front matter with Jekyll](lessons/012-write-posts-pages-and-front-matter-with-jekyll.md)
- [Use supported Jekyll plugins and dependencies](lessons/013-use-supported-jekyll-plugins-and-dependencies.md)
- [Build a site with a static-site generator](lessons/014-build-a-site-with-a-static-site-generator.md)
- [Create a custom GitHub Actions Pages workflow](lessons/015-create-a-custom-github-actions-pages-workflow.md)
- [Understand Pages artifacts and deployment actions](lessons/016-understand-pages-artifacts-and-deployment-actions.md)
- [Set workflow permissions and protect deployments](lessons/017-set-workflow-permissions-and-protect-deployments.md)
- [Test and build the site in continuous integration](lessons/018-test-and-build-the-site-in-continuous-integration.md)
- [Preview changes and deploy from the default branch](lessons/019-preview-changes-and-deploy-from-the-default-branch.md)
- [Use environments, approvals, and deployment concurrency](lessons/020-use-environments-approvals-and-deployment-concurrency.md)
- [Configure a custom domain](lessons/021-configure-a-custom-domain.md)
- [Configure DNS records for apex domains](lessons/022-configure-dns-records-for-apex-domains.md)
- [Configure DNS records for subdomains](lessons/023-configure-dns-records-for-subdomains.md)
- [Enable HTTPS and troubleshoot certificates](lessons/024-enable-https-and-troubleshoot-certificates.md)
- [Understand domain verification and DNS security](lessons/025-understand-domain-verification-and-dns-security.md)
- [Create a custom 404 page and redirects](lessons/026-create-a-custom-404-page-and-redirects.md)
- [Add search metadata and social previews](lessons/027-add-search-metadata-and-social-previews.md)
- [Improve accessibility and responsive design](lessons/028-improve-accessibility-and-responsive-design.md)
- [Optimize images, assets, and site performance](lessons/029-optimize-images-assets-and-site-performance.md)
- [Add forms and client-side interactivity safely](lessons/030-add-forms-and-client-side-interactivity-safely.md)
- [Integrate third-party APIs without exposing secrets](lessons/031-integrate-third-party-apis-without-exposing-secrets.md)
- [Use versions and release notes for documentation sites](lessons/032-use-versions-and-release-notes-for-documentation-sites.md)
- [Manage secrets and sensitive data in static sites](lessons/033-manage-secrets-and-sensitive-data-in-static-sites.md)
- [Understand site visibility, privacy, and limitations](lessons/034-understand-site-visibility-privacy-and-limitations.md)
- [Use caching, artifacts, and build optimization](lessons/035-use-caching-artifacts-and-build-optimization.md)
- [Monitor deployments and troubleshoot build failures](lessons/036-monitor-deployments-and-troubleshoot-build-failures.md)
- [Debug custom-domain, DNS, and HTTPS problems](lessons/037-debug-custom-domain-dns-and-https-problems.md)
- [Maintain dependencies, themes, and workflows](lessons/038-maintain-dependencies-themes-and-workflows.md)
- [Choose Pages or another hosting platform](lessons/039-choose-pages-or-another-hosting-platform.md)
- [Capstone: build and publish a complete site](lessons/040-capstone-build-and-publish-a-complete-site.md)

## Official documentation

- [GitHub Pages documentation](https://docs.github.com/en/pages)
- [Creating a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)
- [Using custom workflows with GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
- [Managing a custom domain for your GitHub Pages site](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)

## License

These notes are provided under the MIT License. See [LICENSE](LICENSE).
