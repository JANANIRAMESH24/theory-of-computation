
#include <stdio.h>
#include <string.h>

int main()
{
    char str[100];
    int i, valid = 1;

    printf("Enter a string: ");
    scanf("%s", str);

    if (str[0] != 'a')
        valid = 0;

    for (i = 0; str[i] != '\0'; i++)
    {
        if (str[i] != 'a' && str[i] != 'b')
        {
            valid = 0;
            break;
        }
    }

    if (str[strlen(str) - 1] != 'a')
        valid = 0;

    if (valid)
        printf("String is ACCEPTED by DFA");
    else
        printf("String is REJECTED by DFA");

    return 0;
}
