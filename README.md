# Zadanie #3: Wykrywanie krzeseł i liczenie wolnych miejsc

Projekt realizujący detekcję obiektów na obrazie w celu zliczania wolnych oraz zajętych miejsc siedzących.

## Zastosowane technologie i metody
* **Model detekcji:** YOLOv8 (`yolov8n.pt`) przetrenowany na zbiorze COCO (detekcja klas `chair` oraz `person`).
* **Preprocessing obrazu (OpenCV):**
  * **Filtracja bilateralna:** redukcja szumów matrycy z zachowaniem ostrych krawędzi obiektów.
  * **CLAHE (Contrast Limited Adaptive Histogram Equalization):** wyrównanie histogramu w przestrzeni barw LAB (kanał jasności `L`), co poprawia skuteczność detekcji krzeseł w zacienionych strefach pomieszczenia.
* **Algorytm klasyfikacji stanu miejsca:** Obliczanie współczynnika nakładania się ramek detekcji (IoU) pomiędzy wykrytym krzesłem a osobą. Przekroczenie progu `0.20` klasyfikuje miejsce jako zajęte.

## Uruchomienie w Google Colab
1. Otwórz plik notatnika `.ipynb` w środowisku **Google Colab**.
2. Uruchom pierwszą komórkę instalującą wymagane biblioteki (`ultralytics` oraz `opencv-python-headless`).
3. Uruchom drugą komórkę z głównym kodem – skrypt automatycznie pobierze obraz testowy, wykona preprocessing, przeprowadzi detekcję i wyświetli wynikowy obraz (`wynik.jpg`) z zaznaczonymi wolnymi (zielone ramki) oraz zajętymi (czerwone ramki) krzesłami.
