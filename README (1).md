# Supermart Grocery Sales Dashboard

**Student:** Sujal Kukade  |  **Tool used:** Power BI

## 1. Project overview
The management team wants to understand sales, profit, products, discounts and geographic performance in one place. This interactive dashboard helps them answer business questions without going through the complete dataset.

## 2. Dataset
The dataset has 9,994 rows and 11 columns, covering 3 January 2015 to 30 December 2018. All orders are from Tamil Nadu.

The project brief had four objectives:
- **Overall sales:** total sales and profit, category share, sales over time and top regions.
- **Product performance:** top categories and sub-categories, and products with high sales but low profit.
- **Profit and discount:** profit by category and region, and the link between discount and profit.
- **Geographic performance:** top states and cities, and locations with high sales but low profit.

## 3. Data preparation
- **Checks done:** no missing values or duplicate rows were found. Order dates were written in two styles and were converted to one format.
- **Fields I created:** Year, Month, Month No and Month Year.
- **Cancelled and returned orders:** the dataset has no order status or return column, so all rows are included.

## 4. KPI definitions
- Total Sales = `SUM(Sales[Sales])`
- Total Profit = `SUM(Sales[Profit])`
- Profit Margin % = `DIVIDE([Total Profit], [Total Sales])`
- Total Orders = `DISTINCTCOUNT(Sales[Order ID])`
- Avg Discount = `AVERAGE(Sales[Discount])`

Return Rate % is not reported because the dataset has no return information.

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

## 6. Key findings
1. Total sales are 14.96M and total profit is 3.75M, a 25.05% profit margin.
2. Sales grew about 67%, from 2.98M in 2015 to 4.98M in 2018.
3. Eggs, Meat & Fish is the top category, with 15.16% of total sales.
4. West is the top region, with about 32% of total sales.
5. Health Drinks and Soft Drinks are the top sub-categories, together giving about 14% of sales.
6. Kanyakumari has the highest sales (706,764), but its margin (24.37%) is below the overall margin. Vellore has the highest profit.
7. There is no meaningful relationship between discount and profit.

## 7. Recommendations
1. Plan stock for Health Drinks and Soft Drinks, as they lead sales (finding 5).
2. Review costs and pricing in Kanyakumari, where margin is below average despite high sales (finding 6).
3. Test whether discounts actually increase sales before continuing them, as discount level shows no clear link with profit (finding 7).

## 8. How to use the dashboard
The dashboard has four pages: Overview, Product Analysis, Profit & Discount, and Geographic Analysis. Use the menu buttons on the left to move between them.

Use the Year, Month, Region, Category and Sub Category slicers at the top to filter the results. Choose **All** or clear a slicer to remove its filter.

## 9. Limitations
- The data covers only Tamil Nadu, so states cannot be compared.
- The North region has only one order, so no conclusion should be drawn about it.
- Returns and cancellations are not covered.
- The discount finding shows association only, not the effect of discounts on demand.
