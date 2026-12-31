```c
float atof(const char* str)
{
    int i = 0, sign = 0, integer = 0, point = 0;
    float float_num = 0, decimal = 1;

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

    while(str[i] != 0)  {
        if(str[i] > '9' || str[i] < '0')   {
            return -1;
        }

        if(point == 0)  {
            integer = (integer * 10) + (str[i++] - '0');
        }
        else {
            decimal /= 10.0;
            float_num += ((str[i++] - '0') * decimal);
        }

        if(str[i] == '.')   {
            point = 1;
            i++;
        }
    }

    float_num += integer;

    if(sign)    {
        float_num = -float_num;
    }

    return float_num;
}
```