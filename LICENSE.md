void calc(int *p, int n, int *min, int *max, float *avg)
{
    *min = *max = *p;
    int sum = 0, cnt = n;

    while (n--)
    {
        if (*p < *min) *min = *p;
        if (*p > *max) *max = *p;
        sum += *p++;
    }
    *avg = (float)sum / cnt;
}
