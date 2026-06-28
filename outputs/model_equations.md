
# Task 3: Dummy Variables Creation

## Categorical Variable Used

The **Region** variable was selected for dummy variable creation because regression models require numerical inputs.

Original Categories:
* North
* East
* South
* West

### Reference Category

**East** was selected as the reference category.

The reference category was intentionally omitted from the regression model to avoid the **dummy variable trap**, where including all categories would create perfect multicollinearity.

### Dummy Variables Created

| Dummy Variable | Description                      |
| -------------- | -------------------------------- |
| Region_North   | 1 if Region = North, otherwise 0 |
| Region_South   | 1 if Region = South, otherwise 0 |
| Region_West    | 1 if Region = West, otherwise 0  |

### Example

| Region | Region_East | Region_South | Region_West |
| ------ | :---------: | :----------: | :---------: |
| East   |      0      |       0      |      0      |
| North  |      1      |       0      |      0      |
| South  |      0      |       1      |      0      |
| West   |      0      |       0      |      1      |

These dummy variables were used as independent variables in the multiple regression model.
The **East** region acts as the baseline against which the effects of the other regions are compared.
-------


## Categorical Variable Used

The **Store Type** variable was selected for dummy variable creation because regression models require numerical inputs.

Original Categories
* Airport
* Mall
* Downtown
* Residential

### Reference Category

**Airport** was selected as the reference category.

The reference category was intentionally omitted from the regression model to avoid the **dummy variable trap**, where including all categories would create perfect multicollinearity.

### Dummy Variables Created

| Dummy Variable | Description |
| -------------- | ----------------------------------------- |
| StoreType_Mall | 1 if Store Type = Mall, otherwise 0 |
| StoreType_High street | 1 if Store Type = High street, otherwise 0 |
| StoreType_Residential | 1 if Store Type = Residential, otherwise 0 |

### Example

| Store Type | StoreType_Mall | StoreType_Downtown | StoreType_Residential |
| ---------- | :------------: | :----------------: | :-------------------: |
| Airport    | 0              | 0                  | 0                     |
| Mall       | 1              | 0                  | 0                     |
| High street| 0              | 1                  | 0                     |
| Residential| 0              | 0                  | 1                     |

These dummy variables were used as independent variables in the multiple regression model.
The **Airport** store type acts as the baseline against which the effects of the other store types are compared.

-------------------------------------------------------------------------------------------------------------------



# Task 8 - Model Equations

# 1. Simple Regression Equations

## Model 1: Monthly Sales vs. Marketing Spend

### Regression Equation

**Monthly Sales = 560,777.35 + (2.1296 × Marketing Spend)**

### Business Interpretation

This equation indicates that marketing expenditure has a positive impact on monthly sales. For every additional **₹1** invested in marketing, monthly sales are expected to increase by approximately **₹2.13**, assuming other business conditions remain unchanged. This suggests that marketing activities contribute to attracting customers and generating additional revenue.

---

## Model 2: Monthly Sales vs. Footfall

### Regression Equation

**Monthly Sales = 446,410.58 + (35.6780 × Footfall)**

### Business Interpretation

This model shows that customer footfall is strongly associated with sales performance. Each additional customer visiting the store is expected to contribute approximately **₹35.68** to monthly sales. Increasing store traffic through promotions, advertising, and customer engagement initiatives can therefore lead to higher sales.

---

# 2. Multiple Regression Equation

## Monthly Sales vs. Business Performance Factors

### Regression Equation

**Monthly Sales = 115,935.95**
**+ (1.0949 × Marketing Spend)**
**+ (23.6647 × Footfall)**
**+ (31,277.13 × Average Discount %)**
**+ (3,266.98 × Staff Count)**
**+ (2,179.72 × Inventory Availability %)**
**− (2,993.48 × Competitor Distance)**
**+ (18,428.80 × Holiday Flag)**
**+ (12,471.37 × Customer Rating)**
**+ (0.6222 × Monthly Profit)**
**+ (7,545.92 × Region_North)**
**+ (19,912.96 × Region_South)**
**+ (21,822.82 × Region_West)**
**− (21,873.53 × Store Type_High Street)**
**− (8,485.55 × Store Type_Mall)**
**− (38,421.89 × Store Type_Residential)**

This model evaluates the combined influence of several business and operational factors on monthly sales, providing a more comprehensive prediction than the simple regression models.

---

# 3. Explanation of Each Coefficient

| Variable                     | Business Explanation

| **Intercept**                | Represents the baseline monthly sales before considering the effect of the business variables.
                                                                                                   |
| **Marketing Spend**          | Increasing marketing expenditure is associated with higher monthly sales. Investment in advertising and          promotions can help attract more customers and improve revenue.   
                       |
| **Footfall**                 | Higher customer traffic leads to increased sales, making footfall one of the strongest drivers of business    performance.   
                                                                       |
| **Average Discount %**       | Indicates the influence of discounts on sales. Although the relationship is positive, this variable was not statistically significant in the final model and should be interpreted with caution. |

| **Staff Count**              | Stores with more staff generally achieve better sales due to improved customer service and operational efficiency.                  
                                                             |
| **Inventory Availability %** | Maintaining sufficient inventory helps prevent stock-outs and improves customer satisfaction, leading to higher sales.
                                                                          |
| **Competitor Distance**      | A negative coefficient suggests that stores located farther from competitors experienced slightly lower sales after accounting for other business factors.
                                       |
| **Holiday Flag**             | Holiday periods are associated with increased customer demand and higher monthly sales.   
                                                                                                       |
| **Customer Rating**          | Better customer ratings indicate higher customer satisfaction, which contributes to increased repeat purchases and stronger sales performance.   
                                                |
| **Monthly Profit**           | Higher profit is positively associated with sales; however, because profit is closely related to sales, this variable should be interpreted carefully when making business decisions.            |

---

# 4. Explanation of Dummy Variables

Some variables in the dataset are categorical (such as **Region** and **Store Type**) and cannot be used directly in regression analysis. These variables were converted into **dummy variables**, where:

* **1** indicates that the store belongs to a particular category.
* **0** indicates that it does not.

Region Dummy Variables
* Region_North
* Region_South
* Region_West

Each coefficient shows how monthly sales differ from the reference region while keeping all other business factors constant.

Store Type Dummy Variables
* Store Type_High Street
* Store Type_Mall
* Store Type_Residential

Each coefficient represents the expected difference in monthly sales compared with the reference store type after controlling for the other variables.

---

# 5. Reference Categories Used

To avoid the **dummy variable trap**, one category from each categorical variable was excluded and used as the reference category.

* **Reference Region:** East
* **Reference Store Type:** Airport
The coefficients of the dummy variables are interpreted relative to these reference categories.

---

# 6. Final Model Selected

Multiple Linear Regression Model
The multiple regression model was selected as the final model for business analysis and prediction.

---

# 7. Reason for Selecting the Final Model

The multiple regression model was selected because it provides the most complete understanding of the factors affecting monthly sales.

Compared with the simple regression models, it achieved the highest explanatory power (**R² = 0.8690**), meaning it explains approximately **86.90%** of the variation in monthly sales. This indicates that the model captures most of the important factors influencing sales performance.

From a business perspective, the model demonstrates that monthly sales are influenced by several operational and customer-related factors rather than a single variable. Marketing investment, customer footfall, inventory availability, staffing levels, customer satisfaction, holiday periods, and regional characteristics all contribute to store performance.

Because it considers multiple business drivers simultaneously, the multiple regression model provides more accurate sales predictions and better supports business decisions related to:

* Marketing budget allocation
* Inventory planning
* Workforce management
* Customer experience improvement
* Regional performance analysis
* Sales forecasting
* Strategic business planning

Therefore, the **Multiple Linear Regression Model** is recommended as the final model because it offers the highest predictive accuracy and the greatest practical value for business decision-making.








