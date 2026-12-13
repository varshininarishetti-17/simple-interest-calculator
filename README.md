# Simple Interest Calculator

A simple, lightweight utility that calculates **Simple Interest** and the **Total Amount** based on the principal amount, annual rate of interest, and time period.

---

## Formula

The calculator uses the standard simple interest formula:

$$\text{Simple Interest (SI)} = \frac{P \times R \times T}{100}$$

$$\text{Total Amount (A)} = P + \text{SI}$$

Where:
- **P** = Principal amount (initial investment or loan)
- **R** = Annual interest rate (in percentage, `%`)
- **T** = Time period (in years)

---

## Features

- Calculates simple interest accurately for any positive principal, rate, and duration.
- Displays both the accrued interest and the final payable/receivable amount.
- Easy-to-follow example implementation in Python and Bash/Shell.

---

## Usage Examples

### Shell Script (`simple-interest.sh`)

```bash
#!/bin/bash
# Simple Interest Calculator

echo "Enter the principal:"
read p
echo "Enter rate of interest per year:"
read r
echo "Enter time period in years:"
read t

s=`expr $p \* $t \* $r / 100`
echo "The simple interest is: "
echo $s
```

### Sample Calculation

- **Principal (`P`):** 10,000
- **Rate (`R`):** 5% per annum
- **Time (`T`):** 3 years

```text
Simple Interest = (10000 * 5 * 3) / 100 = 1,500
Total Amount    = 10000 + 1500 = 11,500
```

---

## License

This project is licensed under the Apache License 2.0.
