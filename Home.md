## find the gap between one time interval and lot of other time interval 
1. Given a red tape and a set of blue tapes. Tape is represented by interval. We paste red tape on the line first and paste blue tapes onto the line later. If blue tapes have overlap with red tape, the overlapping part will be covered by blue tapes. You need to return a boolean to indicate whether red tape is visible at the end.


Ex:
[12,21] and [-1,6] 
-1,-6 and  [12,21]

Blue  ~~~~~~~~~~~~~~~~~~~~~~~~~           [12 21]
Red   ===============================       [-1,6]
|-----|-----|-----|-----|-----|-----|-----|-----|-----|
0     1     2     3     4     5     6     7     8     9


1. After analy1. zing there are so many cases that you have to merge intervals in the blue . ( below are multiple cases)
2. first filter out all where blue[i].end <red.start   AND blue[i].start>=red.end and create a list
3. sort this list based on start
4. start the merge process.
5. carry out the algorithm : if blue[i].end<blue[i+1].end ==> true


Case 1
<--> <--> <-----------> <-->
             <--->   

Case 2
|--| |--| |----------| 
        |---|

Case 3
       |-----------------| 
|--| |--| |----------| 
        |--------------|

Case 4
       |----| 
|--| |--------||----------| 
        |----------------|


Case 5
                 |---|     |---| |---|
|--| |----| |----------| 
        |------------------|

Case 6
              |--|  |---|        |---| |---|
|--| |----| |----------| 
        |------------------|

Case 6
              |--|  |---|        |---| |---|
|--| |----| |----------| 
        |------------------|













