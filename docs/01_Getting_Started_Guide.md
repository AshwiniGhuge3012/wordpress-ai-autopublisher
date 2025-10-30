# 01 - Getting Started Guide

This guide will walk you through the simple steps of using your automated blog content assistant, from requesting a new blog post to publishing it.

## Your Control Center: The Google Sheet

The Google Sheet is where you manage all your blog post ideas and track their progress. It acts as the central hub for this entire system.

## Step 1: Requesting a New Blog Post

To start a new blog post, simply add a new row to the `Blogging` tab in your Google Sheet. Fill in the following details:

*   **Company:** Enter the client or company name (e.g., `Medium Interactive`, `Cold Outreach`, `DevoreEngraving.com`). This helps the system apply specific rules and publish to the correct WordPress site.
*   **Prompt:** Provide the topic or keywords for the blog post. Be as descriptive as possible to guide the AI.
*   **Image Required:** Enter `True` if you want the AI to generate a custom image for the post, or `False` if not.

Once all other details are filled, set the `Status` column to `pending`. **It is crucial to update the `Status` column last**, as changing it to `pending` will trigger the automated draft generation process.

The `Status` column can have the following values:
*   `pending`: Initiates the draft generation.
*   `generation`: (System-set) The AI is currently generating content.
*   `draft_ready`: (System-set) The draft is complete and ready for your review.
*   `approved`: Initiates the publishing process.
*   `publishing`: (System-set) The post is currently being published to WordPress.
*   `published`: (System-set) The post has been successfully published.
*   `error`: (System-set) An error occurred during processing.

## Step 2: Reviewing the AI Draft

After the system has finished generating the draft, the `Status` column for your row will change to `draft_ready`. At this point, you can review the generated content:

*   **Title:** Check the suggested title for your blog post.
*   **HTML Article:** Read the full article content, which will be in a web-friendly HTML format.
*   **Image URL:** If you requested an image, a URL to the generated image will be provided.

Take your time to review everything. 

## Step 3: Publishing Your Post

Once you are happy with the draft, simply change the `Status` column to `approved`.

The system will then automatically take the generated content and image, and publish it to the designated WordPress website. After successful publication, the `Status` will update to `published`, and the `Published URL` will be provided in the sheet.
