```c
int atoi(const char* str)
{
    int i = 0, sign = 0, integer = 0;

    if(str[0] == '-')   {
        sign = 1;
        i++;
    }
    else if(str[0] == '+')  {
        sign = 0;
        i++;
    }

    while(integer == 0 && str[i] == '0')    {
        i++;
    }

    while(str[i] != 0)   {
        if(str[i] > '9' || str[i] < '0')   {
            return -1;
        }

        
        integer = (integer * 10) + (str[i++] - '0');

        if(str[i] == '.')   {
            if(str[i+1] >= '5') {
                integer += 1;
            }
            else if(str[i+2] >= '5')    {
                if((str[i+1] + 1) >= '5')   {
                    integer += 1;
                }
            }
            break;
        }
    }

    if(sign)    {
        integer = -integer;
    }

    return integer;
}
```