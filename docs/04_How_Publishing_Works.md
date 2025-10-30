# 04 - How Publishing Works

This document explains the final stage of the automated workflow: publishing your approved blog post to WordPress. This process is triggered when you change the `Status` in your Google Sheet to `approved` and is handled by another Make.com scenario.

## From 'Approved' to 'Published'

Once you've reviewed and are satisfied with the AI-generated draft, changing the `Status` to `approved` initiates the publishing sequence:

1.  **The Green Light:** The system detects the `approved` status in your Google Sheet. It first updates the `Status` to `publishing` to indicate that the post is now in the process of going live.

2.  **Smart Routing to the Correct Website:** The system intelligently identifies the `Company` associated with your blog post. Based on this, it knows exactly which WordPress website to connect to for publishing. This ensures your content always lands on the right platform.

3.  **Going Live on WordPress:** The system takes the `Post ID` (which was recorded when the draft was created) and updates that specific draft post on WordPress. It changes the post's status from `draft` to `publish`, making it live and accessible to your audience.

4.  **Final Update in Your Sheet:** After successfully publishing the post, the system performs a final update in your `Blogging` sheet:
    *   The `Status` column is changed to `published`.
    *   The `Published URL` column is filled with the direct link to your live blog post on WordPress.

Your blog post is now live! You can click on the `Published URL` to view your new content.