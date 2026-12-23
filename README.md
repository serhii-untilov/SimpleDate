SimpleDate for C++
==================

SimpleDate is a small C++ library that provides a `Date` type in the readable
`YYYYMMDD` format.

This makes dates easy to inspect in a debugger without extra converting,
logging, or printing.

It uses an `int` to store a date. For example, 26 January 1980 is stored as
`19800126`.

Relational and arithmetic operators are overloaded so you can compare, shift,
and assign values using standard operators (`=`, `==`, `!=`, `<`, `>`, `<=`,
`>=`, `+`, `-`, `++`, `--`, `+=`, `-=`).

There are also helper methods for date manipulation, such as the beginning or
end of a month, quarter, or year.

Examples of usage
-----------------

### Get current date

```cpp
#include "date.h"

Date now = Date::now();
```

### Initialize

```cpp
Date date(1980, 12, 31);
```

### Set date

```cpp
Date date;
date.setDate(1980, 11, 30);
```

### Get year, month, day from date

```cpp
int year = date.year();
int month = date.month();
int day = date.day();
```

### Get size of a month

```cpp
int monthSize = Date::monthSize(2018, 2); // 28
```

### Check date

```cpp
if (date.isValid())
    ...
```

### Shift date

```cpp
date++;                  // next day
date += 7;               // add 1 week
date.shift(0, 1, 0);     // shift by 1 month
date.shift(1, 0, 0);     // shift by 1 year
date--;                  // previous day
date.shift(-1, 0, 0);    // shift by -1 year
```

### Beginning of a month

```cpp
date.setDate(1980, 12, 31);
date.monthBegin();       // 31.12.1980 -> 01.12.1980
```

### End of a month

```cpp
date.setDate(1980, 12, 15);
date.monthEnd();         // 15.12.1980 -> 31.12.1980
```

### Other helper methods

```cpp
Date date(2010, 8, 25);
date.quarterBegin();     // 01.07.2010
date.quarterEnd();       // 30.09.2010
date.yearBegin();        // 01.01.2010
date.yearEnd();          // 31.12.2010
```

### Interval between 2 dates

```cpp
Date begin(1980, 1, 1);
Date end(1981, 2, 2);
Date interval = Date::diff(begin, end); // 10101 = 1 year 1 month 1 day

interval = Date::diff(end, begin);      // -10101 = -1 year -1 month -1 day
if (interval < 0)
    ...
```

### Convert date to string

```cpp
Date date(2010, 8, 25);
date.toString('-');      // "2010-08-25"
```

Running tests
-------------

```bash
./test.sh
```
