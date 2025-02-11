DataPrep
Kexin Liu kla298@sfu.ca

Feb 7, 2025
Instructor: Dr. Anders Miltner
Course: CMPT 982 - Special Topics in Networks and Systems: Domain-Specific Languages

Introduction/Description
This project aims to implement data preparation tasks (include data cleaning and data visualization) in SQL-like domain-specific language

Domain
领域是面向无或者少量编程经验的数据分析师，商业分析师，或者科研人员，帮助他们用最简单的rule快速做数据转换和清理（这是domain吗还是introduction）。可以用来进行机器学习数据准备，科研数据预处理，商业数据分析。

Motivation
帮助无或者少量编程经验的人降低数据处理的门槛，使用human-readable语言进行常见的数据预处理操作，简化数据预处理流程。

Anticipated Technologies and Approaches
用AST解析DSL
解释器
pandas进行数据操作
matplotlib, seaborn可视化

Project Timeline
week 1-2设计DSL语法，完成DSL parser
week 3 设计interpreter
week 4-5 完成数据预处理比如filter, groupby等功能
week 6 完成数据可视化功能
week 7 test and eval, provide a number of runnable benchmarks
week 8 documentations wrap-up, presentation prepare

# **DataPrep**
**Kexin Liu**  
Email: kla298@sfu.ca  

**Date:** February 7, 2025  
**Instructor:** Dr. Anders Miltner  
**Course:** CMPT 982 - Special Topics in Networks and Systems: Domain-Specific Languages  

---

## **Introduction / Description**  
This project aims to implement data preparation tasks, including **data cleaning** and **data visualization** using a **SQL-like domain-specific language (DSL)**.

---

## **Domain**  
The target users of this DSL are **data analysts, business analysts, and researchers** who have little or no programming experience. This DSL will help them quickly perform **data transformations and cleaning** using simple and human-readable rules.  

It can be used for:  
- **Machine learning data preparation**  
- **Scientific data preprocessing**  
- **Business data analysis**  

---

## **Motivation**  
Many users lack programming skills but need to perform **common data preprocessing tasks**. This project is designed to **lower the barrier** for such users by allowing them to prepare data with **a human-readable DSL**, simplifying the data preprocessing workflow.

---

## **Anticipated Technologies and Approaches**  
- **Abstract Syntax Tree (AST)** to parse the DSL  
- **Interpreter** for executing DSL commands  
- **Pandas** for data manipulation  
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


