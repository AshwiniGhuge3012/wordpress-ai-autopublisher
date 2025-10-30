# 03 - How Drafts Are Created

This document explains what happens behind the scenes when you set a blog post's `Status` to `pending` in your Google Sheet. This process is handled by a Make.com scenario, which automates the content and image generation.

## From 'Pending' to 'Draft Ready'

When you mark a row's `Status` as `pending`, the system springs into action:

1.  **System Acknowledgment:** The first step is to update the `Status` in your Google Sheet to `generation`. This lets you know that the system has received your request and is actively working on it.

2.  **Gathering Guidelines:** The system looks at the `Company` name you provided in the `Blogging` sheet. It then checks the `Rules/Guidelines` sheet to find any specific instructions or preferences you've set for that company. This ensures the AI generates content that matches your brand's voice and requirements.

3.  **Content Generation:** Using your `Prompt` and the company-specific `Rules/Guidelines`, the AI (powered by Gemini) writes the full blog post. It focuses on creating unique, SEO-optimized, and human-like content in HTML format.

4.  **Image Generation (If Requested):** If you set `Image Required` to `True`, the AI will also generate a custom, relevant image for your blog post. This image is then prepared for upload.

5.  **Saving to WordPress as a Draft:** The generated article (HTML) and the image are then automatically sent to your WordPress website. They are saved as a **draft**, meaning they are not yet live and are waiting for your review.

6.  **Updating Your Sheet:** Finally, the system updates the `Blogging` sheet with the AI-generated content:
    *   The `Title` column is filled with the suggested blog post title.
    *   The `HTML Article` column contains the complete article body.
    *   The `Image URL` column provides a link to the generated image.
    *   The `Post ID` is recorded for future reference.
    *   The `Status` is updated to `draft_ready`, indicating that your draft is complete and awaiting your review in the Google Sheet.

At this point, you can review the draft in your Google Sheet and decide if any adjustments are needed before proceeding to publish.