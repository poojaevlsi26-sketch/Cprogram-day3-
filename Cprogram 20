#include <stdio.h>
int main()
{
    int week, day, attendance, present;
    float wage, salary, total = 0;

    printf("Enter daily wage: ");
    scanf("%f", &wage);

    for(week = 1; week <= 4; week++)
    {
        present = 0;

        for(day = 1; day <= 5; day++)
        {
            printf("Enter attendance (1/0): ");
            scanf("%d", &attendance);

            if(attendance == 1)
                present++;
        }

        salary = present * wage;

        printf("Present Days = %d\n", present);
        printf("Weekly Salary = %.2f\n", salary);

        total = total + salary;
    }

    printf("Total Salary = %.2f", total);
    return 0;
}
