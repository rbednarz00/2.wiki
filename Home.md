
# STERO- sprawozdanie z bloku manipulacyjnego

## Projekt 1
Celem projektu pierwszego było napisanie węzła do sterowania Velmą tak, aby podniosła słoik znajdujący się na pierwszym stoliku i przeniosła go na drugi. Świat do symulacji został stworzony w Gazebo, a do planera dołączono wcześniej stworzoną i zapisaną octomapę (w celu planowania ruchu unikając kolizji z przeszkodą w otoczeniu robota).
### Wczytanie świata:

> roscore

Uruchomienie pliku launch dla systemu Velmy w stworzonym świecie:
> roslaunch manipulation_pkg velma_system.launch

Uruchomienie Gazebo:
> roslaunch rcprg_gazebo_utils gazebo_client.launch

Uruchomienie Rviz:
> rosrun rcprg_ros_utils run_rviz.sh

Stworzony świat wygląda następująco:

![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/zdjecia/Zrzut%20ekranu%20z%202022-01-14%2021-41-29.png)

### Stworzenie octomapy

1. Uruchomienie serwera octomapy:
>roslaunch velma_common octomap_server.launch

2. Następnie należy wykonywać ruchy głową i korpusem Velmy, tak aby odsłonić jak największą część mapy. Do tego celu został napisany program "odsloniecie_mapy.py". Program zadaje sekwencje ruchów głową: popatrzenie się w górę a następnie dla kolejnych pozycji korpusu 0, 90 oraz -90 sekwencje ruchów lewo, lewo-dół, prawo-dół i prawo.
> python ~/stero/src/piotrowski-bednarz/manipulation_pkg/scripts/odsloniecie_mapy.py

3. Zapisanie stworzonej mapy:
>rosrun octomap_server octomap_saver nazwa_mapy.ot

Zapisać mapę można w formacie '.bt' oraz '.ot'. Octomapa świata stworzonego na potrzeby symulacji nosi nazwę "mapa_proj1".


### Program do podniesienia słoika i przeniesienia go na drugi stolik.
Plik zawierający rozwiązanie do tego problemu nosi nazwę "projekt1v2.py" (również plik "projekt1.py" zawiera rozwiązanie lecz jest tam sztywno określona pozycja odłożenia słoika na drugim stoliku).


Program ten działanie opiera na skończonym automacie stanów:
1. Inicjalizacja robota i plannera z wczytaną octomapą.
2. Pobranie położeń stolików i słoika.
3. Przełączenie na tryb ruchu w przestrzeni konfiguracyjnej.
4. Ustawienie chwytaka przy stoliku pierwszym (ściśle określone parametry).

![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/zdjecia/projekt1/Zrzut%20ekranu%20z%202022-01-14%2021-41-29.png)

5. Przełączenie na tryb ruchu w przestrzeni operacyjnej.
6. Ruch chwytaka pod słoik w trybie ruchu.

![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/zdjecia/projekt1/Zrzut%20ekranu%20z%202022-01-14%2021-42-00.png)

7. Chwyt.

![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/zdjecia/projekt1/Zrzut%20ekranu%20z%202022-01-14%2021-42-14.png)

8. Podniesienie słoika.

![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/zdjecia/projekt1/Zrzut%20ekranu%20z%202022-01-14%2021-42-46.png)

9. Przełączenie na tryb ruchu w przestrzeni konfiguracyjnej.
10. Przeniesienie słoika nad drugi stolik: tworzona jest lista punktów (układających się w kształt kwadratu) znajdujących się na środku stolika drugiego, w których można odstawić słoik, a następnie liczona jest odwrotna kinematyka dla każdego z nich i dla wybranej konfiguracji położeń w stawach wykonywana jest ruch.

![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/zdjecia/projekt1/Zrzut%20ekranu%20z%202022-01-14%2021-43-47.png)

11. Przełączenie na tryb ruchu w przestrzeni operacyjnej.
12. Otworzenie chwytaka.

![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/zdjecia/projekt1/Zrzut%20ekranu%20z%202022-01-14%2021-44-13.png)

13. Uniesienie chwytaka.
14. Przełączenie na tryb ruchu w przestrzeni konfiguracyjnej.
15. Powrót do pozycji początkowej.

![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/zdjecia/projekt1/Zrzut%20ekranu%20z%202022-01-14%2021-45-36.png)
![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/zdjecia/projekt1/Zrzut%20ekranu%20z%202022-01-14%2021-46-27.png)

* W przestrzeni konfiguracyjnej ruch planowany jest przy pomocy plannera.

Komendy do uruchomienia:
> roscore

> roslaunch manipulation_pkg velma_system.launch

> roslaunch rcprg_gazebo_utils gazebo_client.launch

> rosrun rcprg_ros_utils run_rviz.sh

Planner należy uruchomić komendą:
>roslaunch velma_ros_plugin velma_planner.launch

Włączenie nadawania pozycji stolików oraz słoika następuje przez wywołanie komendy:
>roslaunch manipulation_pkg proj1_utils.launch

Octomapa wczytywana jest za pomocą komendy:
>rosrun octomap_server octomap_server_node /home/student/stero/src/piotrowski-bednarz/manipulation_pkg/octomap/mapa_proj1.bt

Uruchomienie programu:
>python ~/stero/src/piotrowski-bednarz/manipulation_pkg/scripts/projekt1v2.py

## Projekt 2
Celem tego projektu było stworzenie węzła do otwierania szafki przez Velme oraz stworzenie świata do symulacji.

### Opis programu
Program do wykonywania zadania otwarcia szafki znajduje się w pliku "projekt2.py".
Kolejność działania:
1. Inicjalizacja Velmy i plannera.
2. Pobranie położenia klamki.
3. Przełączenie na tryb ruchu w przestrzeni konfiguracyjnej.
4. Wykonanie trajektorii (do pozycji chwytaka blisko klamki) wyznaczonej przez planner (konfiguracja stawów liczona przy pomocy odwrotnej kinematyki)

![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/zdjecia/projekt2/Zrzut%20ekranu%20z%202022-01-14%2021-53-11.png)

5. Przełączenie na tryb ruchu w przestrzeni operacyjnej.
6. Niepełne zamknięcie chwytaka.

![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/zdjecia/projekt2/Zrzut%20ekranu%20z%202022-01-14%2021-53-39.png)

6. Ruch chwytaka pod klamkę.
7. Stopniowe podjeżdżanie pod klamkę i domykanie chwytaka (tak aby chwytak złapał klamkę i nie połamał drugiej).

![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/zdjecia/projekt2/Zrzut%20ekranu%20z%202022-01-14%2021-55-24.png)

8. Stopniowe otwieranie szafki.

![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/zdjecia/projekt2/Zrzut%20ekranu%20z%202022-01-14%2021-55-48.png)
![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/zdjecia/projekt2/Zrzut%20ekranu%20z%202022-01-14%2021-56-19.png)

9. Delikatne otwarcie chwytaka i oddalenie od klamki.

![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/zdjecia/projekt2/Zrzut%20ekranu%20z%202022-01-14%2021-57-20.png)

10. Popychanie drzwiczek chwytakiem do momentu całkowitego otwarcia szafki.

![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/zdjecia/projekt2/Zrzut%20ekranu%20z%202022-01-14%2021-58-59.png)
![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/zdjecia/projekt2/Zrzut%20ekranu%20z%202022-01-14%2021-59-25.png)

11. Przełączenie na tryb ruchu w przestrzeni konfiguracyjnej.
12. Powrót do pozycji początkowej.

![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/zdjecia/projekt2/Zrzut%20ekranu%20z%202022-01-14%2022-00-14.png)


### Uruchomienie:
>roscore

>roslaunch manipulation_pkg velma_system2.launch

>roslaunch velma_ros_plugin velma_planner.launch

>rosrun rcprg_ros_utils run_rviz.sh

>roslaunch rcprg_gazebo_utils gazebo_client.launch

>roslaunch manipulation_pkg proj2_utils.launch

>python ~/stero/src/piotrowski-bednarz/manipulation_pkg/scripts/projekt2.py



## SysML

### Diagram wymagań
Są to założenia stawiane naszemu systemowi.

1. Wymagania funkcjonalne (określają do czego ma służyć nasz system):
![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/sysml/diagram_wymaga%C5%84.jpg)

### Diagram sekwencji
Diagram obrazuje sekwencje działań wykonywanych podczas otwierania szafki podczas projektu 2. Niektóre sekwencje działań dla funkcji zostały uproszczone i pokazano tylko, że są wykonywane (przypadki Self Message).

![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/sysml/sek1.jpg)
![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/sysml/sek2.jpg)
![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/sysml/sek3.jpg)
![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/sysml/sek4.jpg)

### Diagram stanów
Kolejne stany naszego węzła przedstawione są poniżej:
![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/sysml/automat_stanow.jpg)