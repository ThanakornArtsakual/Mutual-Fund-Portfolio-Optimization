# Mutual Fund Portfolio Optimization

โปรเจกต์การจัดพอร์ตลงทุนโดยใช้กองทุนรวม (Mutual Funds) ด้วยแนวคิด Modern Portfolio Theory (MPT) โดยใช้ Python ในการวิเคราะห์ข้อมูลกองทุนและทำ Portfolio Optimization เพื่อหาสัดส่วนการลงทุนที่เหมาะสม โดยมีเป้าหมายในการเพิ่มผลตอบแทนต่อหน่วยความเสี่ยงให้สูงที่สุด (Maximize Sharpe Ratio)

## Project Workflow

การดำเนินงานแบ่งออกเป็น 2 ขั้นตอนหลัก ดังนี้

### 1. Raw Data Preparation
**File: `01_Raw_Data.ipynb`**

ใช้สำหรับรวบรวมและดาวน์โหลดข้อมูลกองทุนรวม (Mutual Funds) เพื่อนำมาเตรียมเป็นชุดข้อมูลสำหรับใช้ในการวิเคราะห์และจัดพอร์ตลงทุนในขั้นตอนถัดไป

### 2. Portfolio Optimization
**File: `02_Mutual_fund_Optimization.ipynb`**

นำข้อมูลกองทุนจากขั้นตอนแรกมาวิเคราะห์ผลตอบแทนและความเสี่ยง ก่อนดำเนินการ Portfolio Optimization เพื่อหาสัดส่วนการลงทุนที่เหมาะสม โดยใช้วิธี Maximize Sharpe Ratio ภายใต้ข้อจำกัดของสัดส่วนการลงทุนที่กำหนด

## Tools &Libraries
- Python
- PyThaiNav
- Pandas
- NumPy
- SciPy
- Matplotlib
