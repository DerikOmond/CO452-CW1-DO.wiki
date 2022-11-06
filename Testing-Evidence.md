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
Insert sufficient screen shots to illustrate that all the features work.

### Main Menu
![Main Menu Screenshot](https://github.com/DerekPeacock/Friday03/blob/main/images/MainMenu.png)
![Main Menu](https://github.com/DerikOmond/CO452-CW1-DO/blob/main/Images/MAIN%20MENU.png)

### Main Menu Print All Songs
![Print All Songs Screenshot](https://github.com/DerekPeacock/Friday03/blob/main/images/PrintAllSongs.png)
![Printing all songs](https://github.com/DerikOmond/CO452-CW1-DO/blob/main/Images/PRINTING%20SONGS.png)

### Add Song
![Add Song Screenshot](https://github.com/DerekPeacock/Friday03/blob/main/images/AddSong.png)
![Adding song](https://github.com/DerikOmond/CO452-CW1-DO/blob/main/Images/ADDING%20SONG.png)

### Delete Song
![Delete Song Screenshot](https://github.com/DerekPeacock/Friday03/blob/main/images/DeleteSong.png)
![Removing song](https://github.com/DerikOmond/CO452-CW1-DO/blob/main/Images/REMOVE%20SONG.png)

### Minimum Count (top songs)
![Print Top Songs Screenshot](https://github.com/DerekPeacock/Friday03/blob/main/images/PrintTopSongs.png)
![Minimum play count](https://github.com/DerikOmond/CO452-CW1-DO/blob/main/Images/PRINTING%20TOP%20SONGS.png)

### Playing Music
![Playing song](https://github.com/DerikOmond/CO452-CW1-DO/blob/main/Images/PLAYING%20SONG.png)

### Exit Program
![Closing program](https://github.com/DerikOmond/CO452-CW1-DO/blob/main/Images/EXIT%20PROGRAM.png)

### Black Box Tests on Menu Choice

You need to test all the valid choices in the menu such as 1 to 5 and a values < 1 and > 5, and
a value that is not a valid integer.

| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Menu Choice | choice = 1 | Add Song Called | Add Song called | ok |
| Menu Choice | choice = 2 | Delete Song Called | Delete Song called | ok |
| Menu Choice | choice = 3 | Print All Song Called | Print All called | ok |
| Menu Choice | choice = 4 | Print Pops Called | Print Pops called | ok |
| Menu Choice | choice = 5 | Quit App | Quit App | ok |
| Menu Choice | choice = 0 | Error Message | Error Message | and try again |
| Menu Choice | choice = 6 | Error Message | Error Message | and try again |
| Menu Choice | choice = "one" | Error Message | Error Message | and try again |

### Black Box Tests on Add Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Add Song | title="Title"<br/>artist="Artist"<br/>plays=99999 | Song added |  |  |

### Black Box Tests on Remove Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Remove Song | id = 3 | Song 3 removed |  |  |
| Remove Song | id = 33 | Error Message |  |  |

### Black Box Tests on Print Songs
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Print All | choice=3 | 10 Songs Printed |   |   |
| Print Top Songs | plays = 1,000,000 | 2 Songs Printed |   |   |
| Print Top Songs | plays = 0 | 10 Songs Printed |   |   |
| Print Top Songs | plays = 1,000,000,000 | 0 Songs Printed |   |   |

## Evaluation
The student should add five limitations or useful extensions that could be added to the application

1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation

