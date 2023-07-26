#include <stdio.h>

int getOddOccurrence(int a[],int n)
{
    int res=0;
    for(int i=0;i<n;i++)
    {
        res=res^a[i];
    }
    return res;
}
int main() 
{
    int n;
    scanf("%d",&n);
    int a[n];
    for(int i=0;i<n;i++)
    {
        scanf("%d",&a[i]);
    }
    
    printf("%d \n",getOddOccurrence(a,n));
	return 0;
    
}