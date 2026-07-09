basic_salary=float(input("Enter basic salary: "))
hra=(20/100)*basic_salary
da=(10/100)*basic_salary
total=basic_salary+da+hra
tax=(5/100)*total
net=total-tax
printf("net salary: ",net)
