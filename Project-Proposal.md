# **DataPrep**
**Kexin Liu**  
Email: kla298@sfu.ca  

**Date:** February 7, 2025  
**Instructor:** Dr. Anders Miltner  
**Course:** CMPT 982 - Special Topics in Networks and Systems: Domain-Specific Languages  

---

## **Introduction**
This project aims to simplify data preparation tasks, including **data cleaning** and **data visualization** using a **SQL-like domain-specific language (DSL)**.

---

## **Domain**  
The target users of this DSL are **data analysts, business analysts, and researchers** who have limited programming knowledge. This DSL will help them quickly perform **data transformations and cleaning** tasks using simple and human-readable rules.  

It can be used for:  
- **Machine learning data preparation**  
- **Scientific data preprocessing**  
- **Business data analysis**  

---

## **Motivation**  
Many users lack programming skills but need to perform **common data preprocessing tasks**. This project is designed to **lower the barrier** for such users by allowing them to prepare data with **a human-readable DSL**, simplifying the data preprocessing workflow.

---

## **Anticipated Technologies and Approaches**  
- **Lark** for parsing the DSL and generate an Abstract Syntax Tree (AST) 
- **Interpreter** for executing DSL commands  
- **Pandas, Numpy** for data manipulation  
- **Matplotlib, Seaborn** for data visualization  

---

## **Project Timeline**  

| **Week** | **Tasks** |
|----------|----------|
| **Week 1-2** | Design DSL syntax and implement DSL parser |
| **Week 3** | Develop the interpreter |
| **Week 4-5** | Implement core data preprocessing functions (e.g., `FILTER`, `GROUPBY`) |
| **Week 6** | Implement data visualization features |
| **Week 7** | Testing and evaluation, provide runnable benchmarks |
| **Week 8** | Finalize documentation and prepare for presentation |


