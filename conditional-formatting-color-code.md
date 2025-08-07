# Excel Conditional Formating

## DueDate Formatting

1. Select the range of cells in a column for which the formatting should apply
2. On the `Home` tab, goto `Conditional Formatting` and slelect `New Rule` </br>
    <img width="446" height="190" alt="image-3" src="https://github.com/user-attachments/assets/56879f14-980a-4d59-bf14-aefbc335b219" />


    <img width="508" height="530" alt="image-4" src="https://github.com/user-attachments/assets/be41e9b3-eee1-4ed8-b6c6-843528becf34" />

3. Create the below 3 rules each one for each color code


**Rule1:**
If the `DueDate` is less than today's date then the cell should be formatted to Red color

Formula:

```
=AND(NOT(ISBLANK(C2)), C2<TODAY())
```

> In the above formula Column C has been used which is the reason you see `C2` in the formula, please change the column in the formula to which ever column you use



<img width="1016" height="484" alt="image-2" src="https://github.com/user-attachments/assets/d2e9aef6-b90f-46ae-9f67-329d74dd09c7" />


**Rule 2:**
If the `DueDate` is between 0 and 60 days then the cell should be formated to Abmer color

Formula:
```
=AND(C2>=TODAY(), C2<=TODAY()+60)
```

<img width="1016" height="476" alt="image-1" src="https://github.com/user-attachments/assets/eb0937d0-123c-44ef-9754-e324394492a9" />


**Rule 3:**
If the `DueDate` is greater than 60 days then the cell should be formatted to Green color

Formula:
```
=C2>TODAY()+60
```

<img width="1012" height="488" alt="image" src="https://github.com/user-attachments/assets/25404ecc-1e05-48fc-aefb-f8252fe42b3b" />

