# 06 - Onboarding a New Company

This guide provides a step-by-step process for adding a new company or website to your automated content workflow. Following these steps will ensure that new clients are correctly integrated into the system.

### Step 1: Update the Google Sheet

First, you need to add the new company to your Google Sheet to make it available for selection.

1.  **Update the Company Dropdown:**
    *   In the `Blogging` sheet, select the entire `Company` column.
    *   Go to `Data` > `Data validation` in the menu.
    *   In the `Criteria` section, add the new company's name to the list of options. Make sure to spell it exactly as you want it to appear.
    *   Click `Save`.

2.  **Add Company-Specific Rules:**
    *   Go to the `Rules/Guidelines` sheet.
    *   Add a new row.
    *   In the `Company` column, enter the new company's name (it must be an exact match to what you added in the dropdown).
    *   In the `Rules/Guidelines` column, add any specific instructions, brand voice notes, or SEO keywords for the AI to use when writing for this company.

### Step 2: Update the "Draft Generation" Scenario in Make.com

Next, you need to tell the system where to save the drafts for this new company.

1.  Log in to your Make.com account and open the **"WordPress Draft Generation (Gemini)"** scenario.
2.  Find the **Router** at the end of the flow (the module that splits the path).
3.  **Add a New Route:** Click the `+` icon on the router to add a new path for the new company.
4.  **Configure the Filter:**
    *   Click on the dotted line of the new route to set up a filter.
    *   Name the filter (e.g., the company's name).
    *   Set the condition to check the `Company` name coming from the Google Sheet. For example: `row_data.Company` `(Text operators: Equal to)` `NewCompanyName`.
5.  **Duplicate the WordPress Modules:**
    *   Clone the existing set of modules for creating a draft (these typically include `Upload Image`, `Get Image ID`, `Add New Post`, and `Update Row`).
    *   Connect your new route to this duplicated set of modules.
6.  **Update the Connection:**
    *   In the duplicated WordPress modules (`Upload Image`, `Add New Post`), click on each one and update the **Connection** to the new company's WordPress website. This is the most critical step to ensure drafts are saved to the correct place.

### Step 3: Update the "Publish on Approval" Scenario in Make.com

Finally, you need to configure the publishing workflow for the new company.

1.  In Make.com, open the **"Wordpress Publish on Approval"** scenario.
2.  Find the main **Router** that splits the flow based on the company name.
3.  **Add a New Route:** Click the `+` icon on the router to add a new path.
4.  **Configure the Filter:**
    *   Click on the new route's filter line.
    *   Name the filter after the new company.
    *   Set the condition to match the new company's name, just as you did in the draft scenario.
5.  **Duplicate the Publishing Modules:**
    *   Clone the existing `MCP Client` and `Google Sheets` modules from another route.
    *   Connect your new route to these cloned modules.
6.  **Update the Connection:**
    *   Click on the cloned `MCP Client` module.
    *   Change the **Connection** to point to the new company's WordPress site.

### Step 4: Google Apps Script (No Changes Needed)

You do **not** need to make any changes to the Google Apps Script. The script is designed to automatically pass the `Company` name from the Google Sheet to the Make.com scenarios. The routing and logic are handled entirely within Make.com.

After completing these steps, your new company will be fully integrated into the automated workflow.
