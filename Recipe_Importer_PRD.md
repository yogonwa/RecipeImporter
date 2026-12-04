**Product Requirements Document (PRD)**

# **Automated Recipe Importer**

## **1. Executive Summary**

### **Product Vision and Goals**

The **Automated Recipe Importer** aims to provide a seamless way to collect, structure, and organize online recipes in a personal Notion database. By automating the parsing and formatting of recipe data, the tool eliminates manual entry and enhances accessibility across devices.

### **Target Audience**

- Home cooks and food enthusiasts
- Individuals who regularly browse and save online recipes
- Users of Notion who want a structured, searchable recipe database

### **Key Value Propositions**

- **Automation**: Eliminates the need for manual data entry.
- **Structured Data**: Ensures recipes are categorized and searchable.
- **Cross-Device Access**: Recipes are accessible from mobile and desktop.
- **Push-Based Triggers**: No reliance on cron jobs; automation occurs in real-time.

### **Success Metrics and KPIs**

- Time saved per recipe import (compared to manual entry)
- Parsing success rate (% of recipes correctly structured)
- Frequency of user-triggered imports per month
- User engagement and retention in Notion database

### **Project Timeline Overview**

1. **Week 1**: Core parsing system and Notion integration completed.
2. **Week 2**: iOS Share Link support implemented.
3. **Weeks 3-4**: iOS OCR app for digitizing paper recipes developed and tested.

---

## **2. Parsing Strategy & Confidence Threshold**

### **Parsing Workflow**

1. **Primary Method: Structured Data Parsing**

   - **Preferred Approach**: Extract structured data using `recipe-scrapers`, leveraging **Schema.org JSON-LD** and **Microdata** when available.
   - Schema data is considered **more reliable** than fallback methods and takes precedence in case of conflicts.

2. **Fallback Logic (If Schema Parsing Fails or is Incomplete)**

   - **Wild Mode Guessing** (`recipe-scrapers` fallback mode)
   - **Ingredient NLP Parsing** (NYT-style ingredient phrase tagger or Zestful API)
   - **GPT-based structured parsing** (LLM-based fallback for unstructured text)

3. **Confidence Threshold for Accepting a Recipe**

   - A recipe must contain at least the following fields to be considered valid: ✅ **Title** ✅ **Ingredients** ✅ **Instructions**
   - If structured data parsing **finds some but not all key fields**, fallback methods are attempted to fill in missing data.
   - **No inferred or auto-generated values**—if data is unavailable, the field remains blank.

4. **Failure Handling & Import Details Block**

   - Every imported recipe will **include an import details block** at the bottom of the Notion page, specifying which method extracted each field and providing a timestamp of the parsing response.
   - Example:
     ```
     { Ingredients: recipe-scraper;  
       Instructions: recipe-scraper wildcard;  
       Photo: LLM;  
       Yield: NOT FOUND;  
       Timestamp: 2025-03-03 14:05 UTC }
     ```
   - If **all parsing attempts fail**, the import details block will indicate a **full error** and include a **failed import flag (emoji)**, while the rest of the Notion page **will not be updated**.
   - Example failure entry:
     ```
     { ❌ ERROR: Parsing failed. No valid recipe data extracted.  
       Timestamp: 2025-03-03 14:10 UTC }
     ```

---

## **3. Automation & Workflow Trigger**

### **Triggering Mechanism**

1. **User Flow:**

   - The user pastes a recipe URL into a new Notion database entry.
   - A **webhook is fired immediately** when the entry is created.
   - The webhook sends the URL to an **AWS API Gateway**, which triggers an **AWS Lambda function** for processing.

2. **Workflow Prioritization:**

   - **Primary Approach (Ideal):** Native Notion automation triggering the webhook.
   - **Fallback Approach (If Needed):** Zapier webhook (adds an extra failure point but ensures compatibility if native automation is not feasible).

3. **Processing Requirements:**

   - The trigger should be **real-time** (not polling-based) to ensure immediate processing.
   - The function will parse the recipe, apply confidence thresholds, and update the Notion page with structured data.
   - If parsing fails, only the **import details block** will be updated in Notion.

4. **Mobile-Friendly Implementation (Future Consideration)**

   - Mobile iOS Share Sheet support will be introduced in **Week 2**.
   - iOS OCR app for digitizing paper recipes will be developed in **Weeks 3-4**.

---

## **4. Data Formatting Guidelines**

### **Notion Recipe Page Layout**

- **Cover Image**: The first available recipe image will be embedded as the Notion page cover. If no image is found, an image will be **fetched based on the recipe title**.
- **Two-Column Layout**: The Notion template will maintain a two-column structure:
  - **Left Column**: Ingredients (with interactive checkboxes) and Yield.
  - **Right Column**: Nutrition Info (if available) and Metadata.
- **Title Formatting**: The recipe name will be the Notion page title (`H1` style).
- **Ingredients Formatting**:
  - Displayed as a **checkbox list**.
  - If ingredients have headers (e.g., “Dough,” “Filling”), they will be grouped under bold subheaders.
- **Instructions Formatting**:
  - Displayed as a **numbered list**.
  - Long paragraphs will be **kept as-is**, without forced step splitting.
- **Tags Formatting**:
  - Multi-select properties with cuisine type emojis (🇲🇽 Mexican, 🇮🇹 Italian, etc.).
- **Import Details Block**:
  - Always placed at the bottom.
  - Includes timestamp for tracking **when the recipe was last parsed**.
  - Displays a **failed import flag (emoji) in case of errors**.
  - Logs **missing fields**, rather than inferring or generating values.

---

## **5. Fallback Handling for Incomplete Recipes**

1. **Missing Images:**

   - If no recipe image is available, an attempt will be made to **fetch an image based on the recipe title** (e.g., via OpenGraph metadata or an image search API).
   - If no relevant image is found, the cover image will remain blank.

2. **Missing Optional Fields:**

   - Fields such as **yield, cooking time, and nutrition info** will be left **blank if unavailable**.
   - These missing fields will be logged in the **import details block**.

3. **Unsupported Sites & Last-Resort Extraction:**

   - If a site is unsupported, a **GPT-based “best-effort” extraction** will be attempted.
   - If GPT extraction fails, the import will log a **❌ ERROR message** in the import details block.

---

## **Next Steps**

- Implement structured data formatting in the Notion API call.
- Finalize the **image fetching mechanism** for missing images.
- Test fallback logic to ensure proper error handling and logging.

---

This update reflects a **realistic one-month project timeline**, with the core parser completed in **Week 1**, iOS sharing in **Week 2**, and OCR implementation in **Weeks 3-4**. Let me know if this works! 🚀

