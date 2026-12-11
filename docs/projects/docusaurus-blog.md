# Blog Template Configuration

This document explains how to configure the Docusaurus blog template in docusaurus.config.ts after creating your own GitHub repository.


## Table of Contents

- [Blog Template Configuration](#blog-Template-Configuration)
  - [Table of Contents](#table-of-contents)
  - [Quickstart](#quickstart)
    - [Prerequisites](#prerequisites)
    - [Installation](#installation)
  - [Configuration Steps](#configuration-Steps)
    

## Quickstart

### Prerequisites

- [Node.js](https://nodejs.org/) (v24 or later recommended)
- [Git](https://git-scm.com/install/)

Import GithubLinkAdmonition from '@site/src/components/GithubLinkAdmonition';

<GithubLinkAdmonition link="https://github.com/wclemence/my-dso-blog.git" 
title="GitHub Tip" 
type="tip">

    Check out this repository to explore the original template and its implementation. 
</GithubLinkAdmonition>

### Installation

1. Create your own repository base on this repository `https://github.com/wclemence/my-dso-blog.git`
2. Clone your repository by running `git clone "YourGitUrlRepo" `
3. Install dependencies with `npm install`
4. Start the development server with `npm start`

After creating and cloning your own repository on GitHub, you can customize the template by following the steps below.

## Configuration Steps

1. Customize the website title

Change the title property in the configuration object to reflect your own blog or portfolio.

Example:

```
title: 'My Developer Portfolio',
```

2. Customize the tagline

Update the tagline property to describe the content and purpose of your blog.

3. Configure the website URL

Set the url property to your GitHub Pages URL.

Example:

```
url: process.env.DEPLOYMENT_URL ?? 'https://wclemence.github.io',

```


4. Configure the GitHub repository URL

Add a new environment variable named GIT_REPOSITORY_URL to your example.env file.

Example:

.env

```
GIT_REPOSITORY_URL=https://github.com/wclemence/my-dso-blog
```


5. Read the repository URL from the environment

Declare a variable in docusaurus.config.ts to read the repository URL from the environment.

```
const gitRepositoryUrl =
  process.env.GIT_REPOSITORY_URL ??
  'https://github.com/wclemence/my-dso-blog';
```


6. Configure the edit URLs

Update the editUrl property in both the docs and blog configurations to use the repository URL.

```
editUrl: gitRepositoryUrl,
```

7. Update the GitHub link in the navigation bar

Set the href property in the navbar configuration to gitRepositoryUrl.

8. Customize the navigation bar

Update the navbar title to reflect your portfolio or blog.

```
navbar: {
  title: 'My Portfolio',
},
```


You can also replace the default logo with your own logo.

9. Customize the footer

Update the footer according to your requirements.

Add a Projects entry to the Docs section:
```
{
  label: 'Projects',
  to: '/docs/projects/overview',
},
```

Remove the Community section if it is not needed.

Update the GitHub link in the More section:

```{
  label: 'GitHub',
  href: gitRepositoryUrl,
},
```

Add a link to the original template repository:

```
{
  title: 'Template Repository',
  items: [
    {
      label: 'Template',
      href: 'https://github.com/Developer-Akademie-DevSecOpsKurs/dev-blog-template',
    },
  ],
},
```


10. Customize the copyright information

Update the copyright information in the footer.

Example:

```
copyright: `Copyright © ${new Date().getFullYear()} Clemence Wandji (CW). Built with Docusaurus and 💚. Extended from the Developer Akademie starter.`,
```

