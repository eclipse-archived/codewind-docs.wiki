## Where are all the blog posts?
* The blog posts are in the `_blog` folder in the codewind-docs repository. 
* The posts use the format YYYY-MM-DD-<post name>.md. The date is used for ordering the posts.
* **Use the eGA date for your post date**
* For your post name, this name will show up as the URL. Use something descriptive. The post date is not used to form the URL (only the post name), so ensure you don't name your post name the same as an existing blog post. That is, 2019-08-21-codewind-is-awesome.md will conflict with 2020-04-01-codewind-is-awesome.md

## Where do I put blog images?
Put the blog images into the `images/blog` folder

## What format are blogs written in?
Markdown is used. Look at the existing blog posts if you need some help with formatting. Also, there are good formatting guides via https://github.com/eclipse/codewind-docs/wiki.

## Post layout by example
### Header data
```
---
layout: post
title: "Introduction to Eclipse Codewind: Build high-quality cloud-native applications faster"
categories: blog
author_picture: images/blog/author_icon_andy_watson.jpeg
author_url: 
author: Andy Watson
blog_description: "Eclipse Codewind is an open source project that makes it easier for developers to create cloud-native applications within their favorite IDE. Codewind initially supports Visual Studio Code, Eclipse..."
permalink: introduction-to-eclipse-codewind-build-high-quality-cloud-native-applications-faster
duration: 2 minutes
tags: [Microservices, Containers, Nodejs, Java, Cloud]
---
```
* layout is always `post`. The layout is generated from `_layouts/post.html`
* title is your post title
* categories is `blog`
* author_picture is the avatar that shows up on the blog preview page `blog.html`
* author_url is currently not used, but it can be used to reference a website the author would like to have when they click on the user's name. (e.g. LinkedIn, Twitter, etc.)
* blog_description is a description of the post. This description shows up on the blog preview page `blog.html`, so it should be brief
* permalink should match your file name
* duration is the time it takes to read the entry
* tags is an array of tags. Tags are currently not used in our blog framework, but will be in the future

### After the header data
Start using markdown to write your post. You are allowed to use HTML.

Notes:
* Images and captions are centre aligned
* Embedded YouTube videos are centre aligned
* Large images have their widths specified
* External links target blank, to ensure a new tab or window opens. Pages within the codewind.dev website can open in the same page

## How often are blog posts published?
Blog posts will be published once a release.