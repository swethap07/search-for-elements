# search-for-elements
//code for searching elements-array//
#include <stdio.h>

int main()
{
    int a[20], n, i, search;
    int found = 0;
    int position;

    printf("Enter limit: ");
    scanf("%d", &n);

    printf("Enter elements into the array:\n");
    for(i = 0; i < n; i++)
    {
        scanf("%d", &a[i]);
    }

    printf("Enter the element to be searched: ");
    scanf("%d", &search);

    for(i = 0; i < n; i++)
    {
        if(search == a[i])
        {
            found = found + 1;
            position = i + 1;
            printf("\nElement found at position %d", i + 1);
        }
    }

    printf("\nElement found %d times", found);

    return 0;
}
