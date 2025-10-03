# 🏨 Hotel Reservations Analysis

## 📌 Project Goal
The goal of this project is to analyze hotel reservation data to uncover booking trends, revenue patterns, customer behaviors, and operational challenges.  
The final deliverable includes a **Power BI Dashboard** with interactive pages for decision-making support.



https://github.com/user-attachments/assets/11893b55-ce8d-4c2e-94f0-b072a3e46095



---

## 📂 Project Steps
1. **Data Preparation**
   - Load the `hotel.csv` file using Python.
   - Check data types and identify missing values.
   - Handle missing values and improve data quality.
   - Replace country codes with country names.
   - Create fact and dimension tables (Customer, Hotel, Market Segment, Country, etc.).
   - Save the cleaned tables as CSV files.

2. **Data Modeling**

   ![data modeling hotel reservations ](https://github.com/user-attachments/assets/7799fd81-3f5e-462f-8053-d2f201ae1b92)



   - Create **DimDate** and **DimTime** tables in Power Query.
   - Build a **Star Schema** in Power BI:
     - **FactReservations** (bookings, cancellations, ADR, revenue, lead time, stay length, etc.)
     - **DimCustomer**, **DimHotel**, **DimMarketSegment**, **DimCountry**, **DimDate**, **DimTime**

4. **Measures (DAX)**

   
![1 measures](https://github.com/user-attachments/assets/0ed8ffaa-6854-45b2-870a-80ba6d61e06b)
![2 measures](https://github.com/user-attachments/assets/89adb4d2-c879-4526-9e44-3c37e28dbb50)

   - A dedicated **Measures Table** was created in Power BI to centralize KPIs, such as:
     - `Total Reservations = COUNTROWS(FactReservations)`
     - `Total Revenue = SUM(FactReservations[Revenue])`
     - `Cancellation Rate = DIVIDE(SUM(FactReservations[IsCanceled]), [Total Reservations])`
     - `Average Lead Time = AVERAGE(FactReservations[LeadTime])`
     - `Average Length of Stay = AVERAGE(FactReservations[StaysInNights])`

6. **Visualization**
   - Build **7 interactive report pages** in Power BI:
     - Overview  
     - Hotel Performance  
     - Revenue Analysis  
     - Customer Insights  
     - Customer Details  
     - Booking & Requests
     -  Track Reservations  

---

## 📊 Dashboard Pages & Key Insights

### 1. Overview


![1](https://github.com/user-attachments/assets/ce159515-5cb4-42e8-9e8a-b46ee6debe54)


- Heavy reliance on **Travel Agents (Offline & Online TA/TO)** for bookings.  
- **Portugal** is the top country for revenue.  
- Average lead time is **110 days** → customers book far in advance.  
- Clear seasonal booking patterns with peaks in **summer** and **December**.  

**Recommendations**  
- Diversify booking channels to reduce reliance on OTAs.  
- Target Portugal with tailored marketing campaigns.  
- Use seasonal peaks for **dynamic pricing** and staff allocation.  

---

### 2. Hotel Performance


![hotel performance](https://github.com/user-attachments/assets/cd7989a9-63e4-430f-8cc9-948859e9d300)


- **City Hotel** generates nearly **double the reservations** of Resort Hotel.  
- City Hotel’s **cancellation rate** is almost double Resort Hotel → high revenue loss.  
- Lead time: City Hotel (**110 days**) vs Resort Hotel (**93 days**).  
- Both hotels peak in **June–September**.  

**Recommendations**  
- Implement **flexible cancellation policies** at City Hotel.  
- Launch **early-bird promotions** for Resort Hotel.  
- Optimize **summer capacity** (staff, rooms, offers).  

---

### 3. Revenue Analysis

![3](https://github.com/user-attachments/assets/86f7f8a7-aa84-4c2c-b5c2-83138a6e2ecd)


- Revenue grew from **$1.9M (2015)** → **$5.6M (2016)**, but dropped to **$4.7M (2017)**.  
- Revenue mainly from **Transient customers**.  
- **Types A & D** are the most profitable customer segments.  
- **August** is the peak month for revenue.  

**Recommendations**  
- Target **corporate/group contracts** for revenue stability.  
- Adjust pricing for **Type A & D** segments.  
- Align marketing with **August peak season**.  

---

### 4. Customer Insights

![4](https://github.com/user-attachments/assets/6d1e6ccf-9af4-4335-924f-201599501794)


- **Transient guests** → majority of revenue, but **>40% cancellation rate**.  
- **Loyalty rate = 3.19%** → very low.  
- **77%** of guests prefer **Bed & Breakfast**.  
- Portugal is the dominant market.  
- **Contract customers** stay longest (avg. 5 days).  
- Families are underrepresented → untapped opportunity.  

**Recommendations**  
- Launch **loyalty program** to retain repeat customers.  
- Focus on **family packages** to diversify customers.  
- Incentivize direct bookings to reduce OTA dependency.  

--

### 5. Booking & Requests

![5](https://github.com/user-attachments/assets/8987976b-1d37-459f-a5e0-e002c2ed1f94)

- **Special requests** rose to ~50% by 2017.  
- **15% of bookings** are modified (mostly direct bookings).  
- **Contract & Group customers** have higher request rates.  
- Parking requests are very low (**6.21%**).  

**Recommendations**  
- Strengthen **special request handling** processes.  
- Tailor offers for **Group & Contract** customers.  
- Promote **direct booking benefits** (e.g., free modifications).  

---

### 6. Track Reservations

![track reservations](https://github.com/user-attachments/assets/892120cd-8dda-4e9a-80f9-aab6f673bac1)

- Reservations show **clear seasonal peaks and valleys**.  
- Delays in bookings and cancellations impact operational planning.  

**Recommendations**  
- Use **forecasting models** to predict demand.  
- Adjust staffing and inventory for **seasonal demand**.  

---

## 🛠 Tools & Technologies
- **Python** (Pandas, NumPy, pycountry) – Data cleaning & preprocessing  
- **Power Query** (M) – Date dimension & transformations  
- **Power BI** – Star schema modeling, DAX measures, dashboards  
  
