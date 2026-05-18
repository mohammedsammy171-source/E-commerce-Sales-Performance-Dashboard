# Power BI Homework: Retail Store Analysis

## Introduction

Welcome to this Power BI homework assignment. The primary objective of this task is to replicate two dashboards – a Sales Performance Dashboard and a Products Performance Dashboard – using Microsoft Power BI Desktop. You will utilize the provided dataset, "E-commerce Dataset.csv", to build these interactive reports. This exercise aims to enhance your skills in data connection, data visualization, creating calculated measures (where applicable and inferable), implementing filters, and designing user-friendly dashboards that mirror the provided examples.

## Setup: Connecting to Data

Begin by launching Power BI Desktop. Your first step is to establish a connection to the data source. Navigate to the 'Home' tab and select 'Get Data'. From the common data sources, choose 'Text/CSV'. Browse your file system and select the "E-commerce Dataset.csv" file provided alongside this assignment. Power BI will display a preview of the data. Ensure the delimiter is correctly identified (usually comma), and check the data types inferred by Power BI. Make any necessary adjustments in the Power Query Editor if needed, although for this assignment, the default import settings should suffice. Once satisfied, click 'Load' to import the data into your Power BI model.

## Dashboard 1: Sales Performance Dashboard

### Page Creation and Setup

Create your first report page by clicking the '+' icon at the bottom of the Power BI Desktop window. Rename this page to "SalesDashboard". This page will house all the visuals related to overall sales performance as depicted in the first reference image.

### Key Performance Indicators (KPIs)

Next, you will create several Card visuals to display key performance indicators prominently. These cards provide a quick overview of critical metrics.

1.  **Total Sales:** Add a Card visual. Drag the 'Sales' field from the dataset into the 'Fields' well. Format the card to display the value clearly, potentially using data labels with appropriate units (e.g., $7.81M as shown).
2.  **Total Profit:** Add another Card visual. Use the 'Profit' field. Format similarly to the Total Sales card (e.g., $3.61M).
3.  **Total Costs:** Create a Card visual. Since 'Total Costs' is not directly available, you might need to infer its calculation if possible (e.g., Sales - Profit) or assume it's a pre-calculated field if it were available in a full PBIX. Based *only* on the image, it shows $361.15K. If a 'Costs' field isn't present, you may need to create a simple measure `Total Costs = SUM('E-commerce Dataset'[Sales]) - SUM('E-commerce Dataset'[Profit])`. Verify if this calculation matches the value shown ($361.15K) after applying relevant filters, or simply display the value as text if the calculation cannot be replicated exactly from the CSV. *Instructor Note: Clarify if students should calculate this or if a 'Costs' field is assumed/provided in a real scenario.*
4.  **T Units Sold:** Add a Card visual using the 'Quantity' field. Format it to show the total units (e.g., 128.37K).
5.  **Average Order Value:** Add a Card visual. This requires a measure. Create a new measure using DAX: `Average Order Value = AVERAGE('E-commerce Dataset'[Sales])`. Format the card to display this value (e.g., $200.36).
6.  **Conversion Rate:** This KPI is complex and likely requires data not present or easily calculable from the provided CSV alone (e.g., number of website visits). The image shows specific rates for Web (89.21%) and Mobile (6.51%). For this exercise, you might create two separate Card visuals displaying these percentages as static text or attempt a simplified calculation if relevant fields (like sessions or unique visitors per device type) were available. *Instructor Note: Advise students on how to handle this. They could create placeholder cards or omit this if calculation isn't feasible.*

### Visualizations

Now, populate the dashboard with various charts and a table to provide deeper insights.

1.  **Product Category Performance by Device Type:** Use a Clustered Bar Chart. Place 'Product_Category' on the Axis, 'Sales' on the Values, and 'Device_Type' on the Legend. Ensure the colors and formatting match the reference image.
2.  **Sales Over Months:** Use a Line Chart. Extract the month from the 'Order_Date' field (Power BI often does this automatically or you can create a Month column). Place the Month on the Axis. Add 'Sales' and 'Profit' to the Values. Adjust line colors (e.g., orange for Sales, blue for Profit) and enable markers if desired, matching the style in the image.
3.  **Total Quantity by Device Type:** Use a Donut Chart. Place 'Device_Type' in the Legend and 'Quantity' in the Values. Enable data labels to show both the quantity and percentage (e.g., Web: 120K (93.34%), Mobile: 9K (6.66%)).
4.  **Total Sales by Payment Method:** Create another Donut Chart. Use 'Payment_method' for the Legend and 'Sales' for the Values. Display data labels with values and percentages.
5.  **Total Sales by Order Priority:** Add a third Donut Chart. Use 'Order_Priority' for the Legend and 'Sales' for the Values. Show data labels with values and percentages.
6.  **Detailed Table:** Add a Table visual. Include the following fields in this order: 'Customer_Id', 'Customer_Login_type', 'Month' (derived from Order_Date), 'Device_Type', 'Gender', 'Payment_method', 'Product_Category', 'Product', 'Shipping_Cost', 'Sales' (rename column header to 'Total Sales' in the visual), 'Quantity'. Ensure the table is formatted for readability and includes totals where appropriate, as seen in the image.

### Filters and Slicers

Implement slicers to allow users to filter the dashboard dynamically.

1.  **Date Range Slicer:** Add a Slicer visual using the 'Order_Date' field. Configure it as a 'Between' slicer type. Set the default range from 01/01/2018 to 30/12/2018 as shown in the header.
2.  **Categorical Slicers:** Add separate Slicer visuals for 'Payment_method', 'Customer_Login_type', 'Order_Priority', and 'Product_Category'. Change their format to dropdown lists for a cleaner look, matching the image.

### Layout and Formatting

Arrange all the visuals (KPI cards, charts, table, slicers) on the canvas to closely match the layout presented in the "Sales Performance Dashboard.png" image. Pay attention to alignment, spacing, titles for each visual, background colors, and font styles to achieve a professional appearance. Add a title bar at the top with the text "Sales Performance Dashboard" and the creator's name if desired.

## Dashboard 2: Products Performance Dashboard

### Page Creation and Setup

Create a second report page and rename it to "ProductsDashboard". This page will focus on product-specific metrics.

### Key Performance Indicators (KPIs)

Add the following KPI cards, similar to the first dashboard:

1.  **Total Sales:** Card visual using the 'Sales' field ($7.81M).
2.  **Total Profit:** Card visual using the 'Profit' field ($3.61M).
3.  **Avg Cost per Customer:** Card visual. This likely requires a measure combining costs and unique customers. If 'Costs' are calculated as `Sales - Profit`, the measure could be `Average Cost per Customer = DIVIDE(SUM('E-commerce Dataset'[Sales]) - SUM('E-commerce Dataset'[Profit]), DISTINCTCOUNT('E-commerce Dataset'[Customer_Id]))`. Format to show the value (e.g., $7.04). *Instructor Note: Clarify calculation or provide guidance.*
4.  **T Units Sold:** Card visual using the 'Quantity' field (128.37K).
5.  **Discount Amount:** Card visual. This might require a measure `Discount Amount = SUM('E-commerce Dataset'[Discount])` if 'Discount' represents the amount, or `Discount Amount = SUM('E-commerce Dataset'[Sales]) * AVERAGE('E-commerce Dataset'[Discount])` if 'Discount' is a percentage rate. Check the data or clarify. The image shows $2.41M. *Instructor Note: Clarify the 'Discount' field's meaning and required calculation.*

### Visualizations

Create the following visuals for product analysis:

1.  **Top 10 Products by Sales:** Use a Bar Chart. Place 'Product' on the Axis and 'Sales' on the Values. Apply a Top N filter in the visual's filter pane, showing the Top 10 products based on 'Sales'.
2.  **Total Sales by Product Category (Sales & Profit):** Use a Stacked Bar Chart. Place 'Product_Category' on the Axis. Add both 'Sales' and 'Total Profit' (either the field or the measure) to the Values. Ensure the legend distinguishes between Sales and Profit.
3.  **Total Sales by Gender:** Use a Donut Chart. Place 'Gender' in the Legend and 'Sales' in the Values. Show data labels with values and percentages.
4.  **Total Sales by Product Category (Distribution):** Add another Donut Chart. Use 'Product_Category' for the Legend and 'Sales' for the Values. Display data labels.
5.  **Total Sales by Order Priority:** Create a Donut Chart similar to the one on the SalesDashboard, using 'Order_Priority' for the Legend and 'Sales' for the Values.
6.  **Shipping Costs by Product:** Use a Bar Chart. Place 'Product' on the Axis and 'Shipping_Cost' on the Values. You might want to filter this or show top products by shipping cost if the list is long, though the image shows specific products.
7.  **Top 10 Average Aging by Product:** Use an Area Chart. Place 'Product' on the Axis and 'Aging' on the Values. Set the aggregation for 'Aging' to Average. Apply a Top N filter in the visual's filter pane to show the Top 10 products based on Average Aging (descending or ascending based on context, image suggests highest aging first). *Instructor Note: Clarify if Top 10 is needed or if specific products are shown.*

### Filters and Slicers

Add the same slicers used in the SalesDashboard page: 'Payment_method', 'Customer_Login_type', 'Order_Priority', 'Product_Category', and the 'Order_Date' range slicer. Ensure they are synchronized across both pages (enable 'Sync slicers' in the View tab if needed, though separate slicers per page as shown is also acceptable).

### Layout and Formatting

Arrange all elements on the "ProductsDashboard" page to match the layout and style of the "Products Performance Dashboard.png" image. Ensure consistency in titles, colors, fonts, and spacing with the first dashboard.

## Navigation

Enhance user experience by adding navigation between the two dashboards. On the "SalesDashboard" page, insert a Button (or a Shape with text) labeled "ProductsDashboard". Go to the 'Action' pane in the button's formatting options, enable it, set the 'Type' to 'Page navigation', and select "ProductsDashboard" as the 'Destination'. Repeat this process on the "ProductsDashboard" page, creating a button that navigates back to the "SalesDashboard". Place these buttons logically, perhaps in the top-left corner as suggested by the icons in the images.

## Submission

Once you have completed both dashboards and ensured they match the provided images as closely as possible given the available data, save your Power BI file. Name the file using the format: `[YourName]_Retail_Analysis.pbix` (replace `[YourName]` with your actual name). Follow the submission instructions provided by your instructor to submit the completed PBIX file.

Good luck!
