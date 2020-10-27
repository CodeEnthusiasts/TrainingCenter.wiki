## What to do if you want to contribute?

Here is the link to join to the Slack group (It was maintained in Polish language but we are switching to English ) : <br>

[Slack](https://join.slack.com/t/codeenthusiastsgroup/shared_invite/zt-ia5ulo7l-INXycC4ZTQcqCERL0m4vBA)

## 1.	Take a look on project graphs and MVP (Minimum Valuable Product) to familiarize yourself with the project:

[MVP](github.com/CodeEnthusiasts/TrainingCenter/wiki/MVP---Project-Vision)

**How can I find project graphs?** <br>
 
[Project graphs - how to find?](res.cloudinary.com/dr6odau4r/image/upload/v1603342216/public/tutorial_svr1mz.png)

## 2.	Find task suitable for you on the Issues section: <br>
[Issues section](github.com/CodeEnthusiasts/TrainingCenter/issues)
![Issues page](https://res.cloudinary.com/dr6odau4r/image/upload/v1603781038/public/issues-sec_jxdjwg.png)

**If you have any question - ask under specific task : <br>**
![Ask about particulars](https://res.cloudinary.com/dr6odau4r/image/upload/v1603781203/public/claimation_kfm0dx.png)

**Assign yourself to the task which you want to work with : <br>**
![Assign yourself](https://res.cloudinary.com/dr6odau4r/image/upload/v1603781329/public/assign_deon1l.png)


## 3.	Create new project from Version Control - Insert project repository address to the URL
![Create](https://res.cloudinary.com/dr6odau4r/image/upload/v1603782030/public/create_gulwhe.png) <br>
Now you have project on your machine remotely connected. <br>
If it is your first commit -> create branch develop : **git branch develop** in terminal

-	Pull data from develop: <br>
a)	git checkout develop -> switch to branch develop <br>
![Checkout](https://res.cloudinary.com/dr6odau4r/image/upload/v1603782278/public/checkout_ekxtgz.png) <br>
b)	**git pull origin develop **-> pull data from repo <br>

-	Create branch with name according to **task title** and **branch type division** <br>


#### Branch type division: 
feature branches <br>
bug branches <br>
hotfix branches <br>
----------
Example : Creating branch for issue : <br>

 Create user entity
**#20** opened 20 hours ago by naslakboss
***

a)	git branch **feature/TC-20** -> create branch **feature/TC-20**
(because creating user entity is new **feauture**, **TC** = TrainingCenter, **20** = number of issues) <br>

b)	git checkout feature/TC-20 -> switch to new branch <br>

c)	Create necessary changes and features, add and commit them <br>

d)	Checkout to develop, and pull origin develop -> pull data from develop to update data <br>

e)	checkout to feature/TC-20 and merge with develop <br>

f)	Push your changes to remote repository: git push origin feature/TC-20 <br>

g)	Make pull request with develop and wait for approval. <br>

## 4.	To merge your feature with develop, at least one person need to check your code. Branch develop is merged to main only with bigger parts.

## 5.	Only maintainers are allowed to merge to develop and main.

## 6.	If you see any mistakes or have any questions ask on the slack.

