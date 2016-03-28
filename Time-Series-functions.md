### Merge Time Series

Creates two regular time series with non-overlapping timewindows and merges them using default settings. Gap is filled by missing values (-901.0 per HEC-DSS conventions) ```

    from vutils import * rts1=RegularTimeSeries('rts1','01jan1980 0100','1hour',[1,2,3,4,5])
    rts2=RegularTimeSeries('rts2','02jan1980 0100','1hour',[10,20,30,40,50])
    mrts=merge([rts1,rts2]) from vdisplay import * tabulate(rts1,rts2,mrts)

### Moving Average, Period Average of Time Series

The functions for math operation are available in vmath. To do a moving average simply call vmath.mov_avg with the desired back length and forward length ```

    import vmath time_series_weekly_avg = vmath.mov_avg(time_series,7,7) 


## Time functions

Time functions are available in the vista.time package. These functions provide ability to define a time point, a time interval (in minutes) and a time window.

###Time Formatting

To read in a time from a string in jython in java's DateFormat

    t1 = time('20041219','yyyyMMdd')

To convert it to a time using standard format (military style)

    t2 = time(t1)

To get the string representation of the time

    print 'Time in original format: ', str(t1), ' & the same time in standard format: ', str(t2) Time in original format: 20041219 & the same time in standard format: 18DEC2004 2400

To get the string representation applying different format style

    from vista.time import DefaultTimeFormat t1.format(DefaultTimeFormat('yyyyMMdd hhmm')) u'20060101 0116'
*Note: The above returns a "unicode" string. use the str() function on it to get a typical string*

To get the equivalent (java.util.Date) in TimeZone GMT do as follows

    print t1.date Sun Dec 19 00:00:00 PST 2004

if you want to convert this to a local timezone use the following to get offset in millisecs 

    offset=TimeZone.getDefault().getOffset(t1.date.time)
    from java.util import Date Date(t1.date.time-offset) Mon Jan 01 01:00:00 PST 1990 

To get time from TimeElement te 

    time(long(te.x)).date 