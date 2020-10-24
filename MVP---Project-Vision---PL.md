## Wizja projektu MVP - TrainingCenter
### LOGOWANIE + REJESTRACJA :
Standardowa rejestracja użytkownika wraz z logowaniem (JWT Token - security)
### PROFIL UŻYTKOWNIKA :
Użytkownik posiada własną stronę profilową na której widnieje obecna waga  i nazwa użytkownika.
### DETALE UŻYTOWNIKA :
Detale użytkownika to np. wzrost, wiek, płeć -> Osobna sekcja
Tutaj użytkownik ma możliwość dodania szczegółów na temat siebie, zmiany hasła a także nazwy.
### SEKCJA UŻYTKOWNIKA - REKORDY:
Rekord – maksymalna wartość wyniku dla danego ćwiczenia -> np. max ciężar na 3 powtórzenia, najkrótszy czas biegu na 1000m.
Rekordy można ustanowić nie tylko dla danego ćwiczenia, ale też dla ćwiczenia + ilości powtórzeń tj. przysiad 100kg x 1,  nie jest tym samym co przysiad 100kg x 10.
Ćwiczenia dzielimy na STRENGTH i ENDURANCE, bo ich wartości są różne (ciężar vs długość, powtórzenia vs czas)<br>
Użytkownik posiada możliwość dodawania rekordów do ćwiczeń które są już utworzone w bazie EXERCISES.
Przykład rekordu : Ćwiczenie podciąganie na drążku, ciężar 5kg + masa ciała, powtórzenia : 3<br>
Ma także tworzenia nieszablonowych rekordów np. skok na bungee z 1000m.<br>
Ten typ niewpasowuje się w żadne z powyższych kryteriów a też jest rekordem.<br>
W tym wypadku konstrukcja encji znacznie się zmienia.<br>
Prócz tego użytkownik może usuwać rekordy, a także wywoływać liste rekordów dla danej nazwy ćwiczenia. Np. wszystkie rekordy dla podciągania na drążku, gdzie wyświetli mu się rekord na każda liczbe powtorzen którą dodał. Niedodane rekordy nie są wyświetlane. Np. przysiad x 5 0kg
### SEKCJA MUSCLE :<br>
Sekcja zawiera bazę mięśni człowieka. Mięsień posiada listę zdjęć i krótki opis
### SEKCJA EXERCISE :
Ćwiczenie jest składową jednostki treningowej. Ćwiczenia dzielimy na siłowe i wytrzymałościowe, z tego samego powodu co podział w sekcji rekordów.
Ćwiczenie siłowe zawiera :<br>
Nazwę, liczbę zaangażowanych mięśni, obrazki, ciężar, liczbę powtórzeń i serii.
Posiada także detale :<br>
Kluczowe elementy techniczne np. patrz przed siebie, nadgarstek sztywno
Tempo : w formacie :czas opuszczania, czas na dole ruchu, czas wyciskania, przerwa miedzy powtórzeniami :<br>
RIR – Reps in Reserve -> Ile powtórzeń w zapasie od upadku mięśniowego = niewykonanie ruchu
Nieuzupełnione detale nie zostają wyświetlone, ze względu na to ze pomimo ich ważności przeciętny użytkownik siłowni nie używa tego typu pojęć
Po najechaniu na nazwę detalu wyświetla się informacja z objaśnieniem co robi i dlaczego -> Jak ja to zrobiłem wyżej<br>
Ćwiczenie wytrzymałościowe zawiera :
Liczbę serii, dystans i czas
Posiada także zaawansowane detale : rytm serca i % v02 MAX<br>
Analogicznie do siłowego, nie są wyświetlane gdy nie zostaną dodane.
Ćwiczenia posiadają przerwę pomiędzy poszczególnymi seriami -> czas odpoczynku<br>
ĆWICZENIA BUDUJĄ SESJE TRENINGOWE : SESJA TRENINGOWA -> jeden trening
### SEKCJA SESJI TRENINGOWEJ:
Składa się z ćwiczeń: Jedna sesja może zawierać np.
Przysiad 3 serie  x 5 powtórzeń x 100kg, 90s przerwy, tempo 1-2-3-1, RIR 3.
Podciąganie na drążku 4 serie  x 5 powtórzeń x masa ciała 60s przerwy, tempo 1-2-3-1, RIR 3.
Brzuszki 6 serie  x 10 powtórzeń x  masa ciała, 50s przerwy, tempo BRAK RIR BRAK.<br>
Sesja zawiera także datę -> kiedy odbywa się trening (dzień tygodnia)
Sesja zawiera ENUM trudność : łatwy, średni ciężki trening<br>
Sesja zawiera także początek i zakończenie (czas, który użytkownik odpala odpowiednim przyciskiem)
Uzytkownik moze dolączyć spostrzezenia po treningu w formie notatki<br>
Użytkownik może tworzyć sesje treningowe wcześniej, i później w trakcie treningu wpisywać tylko odpowiednie detale, np. RIR. Może też je tworzyć na bieżąco, zaczynając z pustym planem na dany trening i wpisując wszystko to co robi (nie polecane, dłuższe przerwy, brak skupienia itd., możemy o tym napisać gdzieś na boku)
### SEKCJA PLANU TRENINGOWEGO:
Plan treningowy to odpowiedni układ sesji treningowych. Przykładowy plan składa się z 12 treningów, które występują np. co 3 dni. Taki plan to po prostu gotowy opis rzeczy które mamy do wykonania na najbliższy czas. Przykładowy plan treningowy wygląda następująco (Excel):

[Example training plan in Excel](https://res.cloudinary.com/dr6odau4r/image/upload/v1603344479/public/trening-example_ut1qpj.png)

Mniej więcej ten sposób będzie wyglądał gotowy utworzony plan, oczywiście z innej oprawie. Dane jednak prezentują się podobnie (bez zdjęć, kluczowych elementów technicznych itd.)
 Plan treningowy posiada swoja datę początkowa i końcową, ma także opis i listę priorytetów – na czym chce skupić się użytkownik w danym planie.
Użytkownik może tworzyć nowe plany, lub stosować gotowe, które będą utworzone w  bazie.
Plan treningowy posiada krotki opis
Posiada także trundość(enum)
### SEKCJA SCHEDULE:
Sekcja posiada po prostu listę planów treningowych na przestrzeni czasu. Użytkownik może porównać dzięki temu dwa plany, zobaczyć ogólną długość planów, liczbę ćwiczeń a także tonaż.
Dodatkowo należy stworzyć jednostki : dystans (mile, km, metry), czas (sekudny, godziny), ciężar(kg, sztabki, własną masa ciałą, lbs) jednostkę powtórzeń (czas, ilość ruchów) a także jednostki długości (wzrost usera : cm i cale)
Damian Naglak
