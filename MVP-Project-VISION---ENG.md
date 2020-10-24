## Vision of the MVP project - TrainingCenter
This description was done only by google translator from native language, so prepare your eyes or correct it (issues)
### LOGIN + REGISTRATION:
Standard user registration with login (JWT Token - security)
### USER PROFILE:
The user has his own profile page with the current weight and username.
### USER DETAILS:
User details are e.g. height, age, gender -> Separate section
Here, the user has the option to add details about himself, change the password and name.
### USER SECTION - RECORDS:
Record - maximum value of the result for a given exercise -> e.g. max weight for 3 repetitions, shortest run time per 1000m.
You can set records not only for a given exercise, but also for an exercise + the number of repetitions, i.e. the 100kg x 1 squat, is not the same as the 100kg x 10 squat.
Exercises are divided into STRENGTH and ENDURANCE, because their values ​​are different (weight vs length, repetitions vs time) <br>
The user has the option of adding records to exercises that are already created in the database
### EXERCISE SECTION:
Exercise is part of a training unit. Exercises are divided into strength and endurance exercises for the same reason as the breakdown in the records section. Strength training includes:
Name, number of muscles involved, pictures, weight, number of repetitions and series. It also has details:
Key technical elements e.g. look ahead, wrist stiff Tempo: in the format: down time, down time, squeeze time, interval between repetitions:
RIR - Reps in Reserve -> How many repetitions in reserve since muscle fall = failure to move Unfinished details are not displayed, due to the fact that despite their importance, the average user of the gym does not use such terms. does and why -> As I did above
Endurance exercise includes: Number of series, distance and time It also has advanced details: heart rhythm and% v02 MAX
Similar to brute force, they are not displayed if they are not added. Exercises have a break between each series -> rest time
EXERCISES BUILD TRAINING SESSIONS:
### TRAINING SECTION:
It consists of exercises: One session may include, for example, a squat 3 series x 5 repetitions x 100 kg, 90s rest, 1-2-3-1 pace, RIR 3. Pull-ups 4 series x 5 repetitions x body weight 60s rest, pace 1-2-3-1, RIR 3. Crunches 6 sets x 10 reps x body weight, 50s rest, pace NO RIR NONE.
The session also includes the date -> when the training takes place (day of the week) The session includes ENUM difficulty: easy, medium hard training
The session also includes the beginning and the end (the time that the user fires with the appropriate button). The user can add post-training observations in the form of a note
The user can create training sessions earlier and later, during the training, enter only the relevant details, e.g. RIR. He can also create them on a regular basis, starting with an empty plan for a given training and entering everything he does (not recommended, longer breaks, lack of focus, etc., we can write about it somewhere on the side)

### TRAINING PLAN SECTION:
A training plan is an appropriate structure of training sessions. An exemplary plan consists of 12 workouts that occur, for example, every 3 days. Such a plan is simply a ready-made description of things that we have to do in the near future. A sample training plan looks like this (Excel):

Example training plan in Excel

A ready-made plan will look more or less this way, of course with a different setting. However, the data is similar (without photos, key technical elements, etc.). The training plan has its own start and end date, it also has a description and a list of priorities - what the user wants to focus on in a given plan. The user can create new plans or use ready plans that will be created in the database. The training plan has a short description. It also has a difficulty (enum)

### SCHEDULE SECTION:
The section simply has a list of training plans over time. The user can then compare two plans, see the overall length of the plans, the number of exercises and the tonnage. Additionally, you need to create units: distance (miles, km, meters), time (seconds, hours), weight (kg, bars, your own body weight, lbs), a repetition unit (time, number of moves) as well as length units (user height: cm and inches) <br>Damian Naglak