basic_salary=float(input("Enter basic salary: "))
float hra=(20/100)*basic_salary
float da=(10/100)*basic_salary
total=basic_salary+da+hra
float tax=(5/100)*total
float net=total-tax
printf("net salary: ",net)
