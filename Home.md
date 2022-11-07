# CW1 Assessment: Testing by Derick Omondi

## Introduction
This wiki page is used to show testing evidence required for the first CO452 Assessment 2022.
My name is at the top, and the content below shows how my console program works.

## Song List App
This is a basic console application that will emulate the main features of a music streaming service such as Spotify or Apple Music. The basic application is able to store a list of song objects. Each song object can store the artist’s name, the song title and the current number of times the song has been played according to youtube.com or another streaming service like Spotify.
  
## Main Features
The application has the following features:
1. Print a table of available songs.
2. Add a new song.
3. Remove a listed song.
4. Display songs according to a minimum view count.
5. Play a listed song on youtube.com.
6. Exit program.

## Testing

### Main Menu
![Main Menu](https://github.com/DerikOmond/CO452-CW1-DO/blob/main/Images/MAIN%20MENU.png)
Table is displayed before options are given in order to give the user the data before making a decision.

### Main Menu Print All Songs
![Printing all songs](https://github.com/DerikOmond/CO452-CW1-DO/blob/main/Images/PRINTING%20SONGS.png)
Songs are printed in the same format as when the program begins, and every time printing list is called.

Continue option is given with all routes, other than 'Exit' and 'Play song on youtube.com'. This stops the need to restart the program in order to return to the main menu.

### Add Song
All songs require 4 pieces of information:
1. Title
2. Artist
3. play count (More suitably from youtube.com)
4. Link to song (provided by youtube.com)

![Adding song1](https://github.com/DerikOmond/CO452-CW1-DO/blob/main/Images/ADDING%20SONG1.png)
![ADDING SONG2](https://github.com/DerikOmond/CO452-CW1-DO/blob/main/Images/ADDING%20SONG2.png)
Any added songs are formatted in the same way as the original songs. This keeps the table neat and consistent

### Delete Song
Like adding songs, taking them away also requires the title and artist attributes in order to find the song in the list.
![Remove song1](https://github.com/DerikOmond/CO452-CW1-DO/blob/main/Images/REMOVE%20SONG1.png)
![Remove song2](https://github.com/DerikOmond/CO452-CW1-DO/blob/main/Images/REMOVE%20SONG2.png)
Again in a similar way, songs removed from the list will not affect the table. It will simply reduce in height due to missing song.

### Minimum Count (top songs)
![Minimum play count](https://github.com/DerikOmond/CO452-CW1-DO/blob/main/Images/PRINTING%20TOP%20SONGS.png)
Minimum is inclusive of user input value. 
For example, 200 million plays also include 200 million plays.

### Playing Music
Like deleting songs, details of the specific songs are need to find and access the correct link.
![Song Link](https://github.com/DerikOmond/CO452-CW1-DO/blob/main/Images/PLAYING%20SONG1.png)
When a song is found matching to the details input by the user, the program confirms if it is the correct song before using the link in the main search engine.

### Exit Program
![Closing program](https://github.com/DerikOmond/CO452-CW1-DO/blob/main/Images/EXIT%20PROGRAM.png)
Past this point, the program would need to be restarted manually. Data that was saved on it in the previous session will not be saved.

### Black Box Tests on Menu Choice

You need to test all the valid choices in the menu such as 1 to 5 and a values < 1 and > 5, and
a value that is not a valid integer.

| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Menu Choice | choice = 1 | Print Songs Called | Print Songs Called | Working |
| Menu Choice | choice = 2 | Add Song Called | Add Song Called | Working |
| Menu Choice | choice = 3 | Remove Song Called | Remove Song called | Working |
| Menu Choice | choice = 4 | Print Songs According to Minimum Views |  Print Songs According to Minimum Views Called | Working |
| Menu Choice | choice = 5 | Play Song | Play song Called | Working |
| Menu Choice | choice = 6 | Exit Program Called | Exit Program Called | Working |
| Menu Choice | choice = 0 | Menu Called | Menu Called | Working |
| Menu Choice | choice = 7 | Menu called | Menu Called | Working |
| Menu Choice | choice = "one" | Return User to Menu | Error Message (Invalid Integer) + Return User to Menu | Working |

### Black Box Tests on Add Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Add Song | title="Title1"<br/>artist="Artist1"<br/>plays=1234567 <br/>link=https://www.youtube.com/ | Song Added | Song Added | Working |
| Add Song | title="Title1"<br/>artist="Artist1"<br/>plays=abcd <br/>link=https://www.youtube.com/ | Error Message | Error Message (Invalid Integer) + Return User to Input | Error Message Will Repeat With Incorrect Data Input |
| Add Song | title="Title1"<br/>artist="Artist1"<br/>plays=1234567 <br/>link=https://theuselessweb.com/ | Song Added | Song Added | Working (Not Strictly youtube.com) |

### Black Box Tests on Remove Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Remove Song | title="Hop Out"<br/>artist="Ghetts" | Song Removed | Song Removed | Working |
| Remove Song | title="HoP OuT"<br/>artist="Ghetts" | Song Removed | Song Removed | Working |
| Remove Song | title="Ho6 7ut"<br/>artist="Ghetts" | Song not Removed | Song not Removed | No Confirmation of Song Being Removed |
| Remove Song | title="Hop Out"<br/>artist="Gh3tt5" | Song not Removed | Song not Removed | No Confirmation of Song Being Removed |

### Black Box Tests on Print Songs
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Print All | choice=1 | 13 Songs Printed |   |   |
| Print Top Songs | Minimum plays = 200,000,000 | 4 Songs Printed with views above or equal to 200,000,000 | 4 Songs printed with views above or equal to 200,000,000  | Working  |
| Print Top Songs | plays = 0 | 13 Songs Printed | 13 Songs Printed  | Working  |
| Print Top Songs | plays = 1,000,000,000 | 0 Songs Printed | 0 Songs Printed  | Working  |

### Black Box Tests on Playing Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Play Song | title="Hop Out"<br/>artist="Ghetts" | Song Link Opened | Song Link Opened | Working |
| Remove Song | title="HoP OuT"<br/>artist="Ghetts" | Song Link Opened | Song Link Opened | Working |
| Remove Song | title="Ho6 7ut"<br/>artist="Ghetts" | Song Link not Opened | Song Link not Opened | No Redirection to Link|
| Remove Song | title="Hop Out"<br/>artist="Gh3tt5" | Song Link not Opened | Song not Removed | No Redirection to Link |

## Evaluation

1. Extension - Songs already stored in the list can be opened on youtube.com through the console simply by specifying the title and artist. the program asks to play the song available, and if agreed, the user is redirected to youtube.com on their primary search engine. More specifically, the location of the song on Youtube.com. Not only can they play songs from the list provided, the user can also add songs to the list with a weblink (preferably music video/audio form youtube.com) associated with the song object.

2. Limitation - The user may find it tedious having to constantly find the web address to use for every new song added.

3. Extension - Song attributes are loaded in a table in order to make use of console space more efficient. It allows more data to be shown without compromising space in the same way a list would. Some users may agree that it is more convenient having all the attributes in rows that stacked one on top of the other. This could especially be seen when song number increases. 

4. Improvement - By spacing the lines of text from each other, it becomes easier to use the console compared to having text packed without the spaces in-between. The readability improves massively when each line is spaced or related lines are kept together.

5. Limitation - Even though when selecting song to play or remove is not case sensitive, a single spelling mistake or punctuation mistake determines whether the program finds the specific song or not.

6. Limitation - Duplicate attributes are not deleted all together. This would mean memory space would be taken by each individual duplicate song object.

