## History Lesson

Since the dawn of time well... before whenever now is, people have had their own opinions on what time is and how they quantify it. The vast majority of society's perception of time has revolved in some form around the revolutions of the Earth, Stars, Planets (and dwarf planets), moons, and the Sun which is technically a star but who is keeping track of all this anyways?.

The last few centuries ish there were really two types of calendars:

- Gregorian Calendar (Tropical year is ~365.242189 days)
  - There is a leap year every year whose number is perfectly divisible by four - except for years which are both divisible by 100 and not divisible by 400, or in simpler terms, every 4 years except for every 100 except for 400, eg 1900 was not a leap year, 2000 was. 2100, 2200, 2300, are not, 2400 is. etc. 
- Julian Calendar (Tropical year is 365.25 days)
  - Leap year every 4 years

We use a Gregorian Calendar these days as its "more accurate" at least moreso than the Julian Calendar.

The history of time is important to understand so we can understand what is happening with the dates in different packages of software:

## Software Nuances

### Excel

The underlying code in excel uses a serial number to define dates and if your cells aren't formatted as a date like `mm/dd/yyyy` then you'll likely see the serial date number.

The serial number is a form of "Julian Date" which in the programming world has become a bit of a misnomer as now most calendars are based on the Gregorian Calendar rather than the Julian Calendar. To simplify our definition of a Julian Date or Julian Day, it is basically a serial number of the days from the beginning of a year. Astronomers have used a Julian date which is a count of days since noon January 1, 4713 BC which actually is based on the Julian Calendar. Excel on the other hand starts their time at January 1, 1900.

The problem is that they assume 1900 was a leap year but as discussed earlier the Gregorian Calendar doesn't have leap years on centuries not divisible by 4. so depending on how you run your conversions if you have dates between 1/1/1900 and 3/1/1900 you may end up being off by a day. 

39448 is the serial number of the date 1/1/2008.

See the following links for more info. but in short they historically kept the bug to be compatible with another software and now it's just too late.

https://support.microsoft.com/en-us/help/214326/excel-incorrectly-assumes-that-the-year-1900-is-a-leap-year
https://support.office.com/en-us/article/DATEVALUE-function-df8b07d4-7761-4a93-bc33-b7471bbff252

Excel on the mac has its starting point at 1/1/1904 to skip the whole leap year issue.

### Convert Serial Date Field Calculator

Convert int to long with python

`int (!field!)`

Field Calculate:

```
datetime.datetime(1899, 12, 30) + datetime.timedelta(days= !StartDate! )
```



Other notes: Sidereal year = 365.014172 (which calendar uses sidereal years?)
