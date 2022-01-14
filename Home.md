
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

11. Otworzenie chwytaka.

![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/zdjecia/projekt1/Zrzut%20ekranu%20z%202022-01-14%2021-44-13.png)

12. Uniesienie chwytaka.
13. Powrót do pozycji początkowej.

![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/zdjecia/projekt1/Zrzut%20ekranu%20z%202022-01-14%2021-45-36.png)
![](https://github.com/STERO-21Z/piotrowski-bednarz/blob/tiago/manipulation_pkg/zdjecia/projekt1/Zrzut%20ekranu%20z%202022-01-14%2021-46-27.png)

* W przestrzeni konfiguracyjnej ruch planowany jest przy pomocy plannera.

Komendy do uruchomienia:
> roscore

> roslaunch manipulation_pkg velma_system.launch

> roslaunch rcprg_gazebo_utils gazebo_client.launch

> rosrun rcprg_ros_utils run_rviz.sh

Włączenie nadawania pozycji stolików oraz słoika następuje przez wywołanie komendy:
>roslaunch manipulation_pkg proj1_utils.launch

Octomapa wczytywana jest za pomocą komendy:
>rosrun octomap_server octomap_server_node /home/student/stero/src/piotrowski-bednarz/manipulation_pkg/octomap/mapa_proj1.bt

Planner należy uruchomić komendą:
>roslaunch velma_ros_plugin velma_planner.launch

Uruchomienie programu:
>python ~/stero/src/piotrowski-bednarz/manipulation_pkg/scripts/projekt1v2.py

## Projekt 2
Celem tego projektu było stworzenie węzła do otwierania szafki przez Velme.

### Uruchomienie:
>roscore

>roslaunch manipulation_pkg velma_system2.launch

>roslaunch velma_ros_plugin velma_planner.launch

>rosrun rcprg_ros_utils run_rviz.sh

>roslaunch rcprg_gazebo_utils gazebo_client.launch

>roslaunch manipulation_pkg proj2_utils.launch

>python ~/stero/src/piotrowski-bednarz/manipulation_pkg/scripts/projekt1v2.py