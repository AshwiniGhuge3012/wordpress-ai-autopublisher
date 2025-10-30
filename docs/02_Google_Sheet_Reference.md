# 02 - Google Sheet Reference

Your Google Sheet is the central hub for managing your blog content. It consists of two main tabs: `Blogging` and `Rules/Guidelines`.

## The `Blogging` Sheet

This sheet is where you initiate and track the progress of each blog post. Below are the key columns and their purposes:

*   **Status:** Indicates the current stage of the blog post. **Always update this column last** after filling in other details to trigger the automation.
    *   `pending`: You've requested a new draft.
    *   `generation`: The AI is actively creating the draft (system-set).
    *   `draft_ready`: The AI has finished the draft, and it's ready for your review (system-set).
    *   `approved`: You've approved the draft for publishing.
    *   `publishing`: The system is actively publishing the post (system-set).
    *   `published`: The post has been successfully published (system-set).
    *   `error`: An issue occurred during processing (system-set).
*   **Site:** (Informational) The specific WordPress site where the blog post will be published.
*   **Company:** The client or company associated with the blog post (e.g., `Medium Interactive`, `Cold Outreach`, `DevoreEngraving.com`). This value is used to fetch specific guidelines and route the post to the correct WordPress site.
*   **Prompt:** Your detailed instructions, topic, or keywords for the AI to generate the blog post content.
*   **Image Required:** Set to `True` if you want the AI to generate a custom image for the post, or `False` if no image is needed.
*   **Title:** (System-set) The AI-generated title for the blog post.
*   **HTML Article:** (System-set) The full blog post content in HTML format.
*   **Post ID:** (System-set) The unique ID assigned to the post in WordPress once it's created as a draft.
*   **Updated At:** (System-set) Timestamp of the last update.
*   **Published URL:** (System-set) The live URL of the blog post once it's published.
*   **Image URL:** (System-set) The URL of the AI-generated image.
*   **Image:** (System-set) Placeholder for image data (internal use).
*   **Error Log:** (System-set) Any error messages encountered during the automation process.

## The `Rules/Guidelines` Sheet

This sheet allows you to provide specific instructions and guidelines to the AI for different companies. The system will automatically look up rules based on the `Company` name you enter in the `Blogging` sheet.

*   **Company:** The name of the company, matching the entries in the `Blogging` sheet.
*   **Site/Client:** (Informational) The associated site or client.
*   **Rules/Guidelines:** Detailed instructions, tone of voice, SEO requirements, or any other specific guidance for the AI when generating content for this company. This ensures the AI's output aligns with your brand's needs.
