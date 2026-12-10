# Technika obrazowa - Zwiększanie rozdzielczości obrazów
>  Założenia projektu:
> 1. Implementacja funkcjonalności powiększania rozdzielczości obrazów, przeprowadzenie testów i porównanie wyników
> 2. Porównanie zwiększania rozdzielczości obrazów dla technik głębokiego uczenia i technik klasycznych

## Spis treści
* [Techniki Interpolacji](#Techniki-Interpolacji)
  * [Wyniki pomiarów](#Wyniki-pomiarów)
  * [Podsumowanie](#Podsumowanie)
* [Techniki Głębokiego Uczenia](#Techniki-Głębokiego-Uczenia)
  * [Wyniki pomiarów](#Wyniki-pomiarów)
  * [Podsumowanie](#Podsumowanie)
* [Porównanie wykorzystywanych metod klasycznych i maszynowych](#Porównanie-Technik)

[Źródła](#Źródła)
[Notatki](#Notatki)

## Techniki Interpolacji 
W tej części projektu używając obrazów testowych zaimplementowaliśmy cztery klasyczne metody interpolacji:
Nearest Neighbor, Bilinear, Bicubic, Lanczos.

Obraz wejściowy w wysokiej i niskiej rozdzielczości:
<div align="center">
<img src="irrelevant/high_astronaut_image.png" width="45%" />
<img src="irrelevant/low_astronaut_image.png" width="45%" />
<div align="left">
 <br> Interpolacja metodą najbliższego sąsiada: <br><br>
</div>
<img src="irrelevant/low_astronaut_image.png" width="45%" />
<img src="irrelevant/nearest_neighbor.png" width="45.9%" />
 <div align="left">
 <br> Interpolacja dwuliniowa: <br><br>
</div>
<img src="irrelevant/low_astronaut_image.png" width="45%" />
<img src="irrelevant/bilinear_interpolation.png" width="45.9%" />
 <div align="left">
 <br> Interpolacja bikubiczna:  <br><br>
</div>
<img src="irrelevant/low_astronaut_image.png" width="45%" />
<img src="irrelevant/bicubic_astronaut.png" width="45.9%" />
 <div align="left">
 <br> Interpolacja metodą Lanczosa: <br><br>
</div>
<img src="irrelevant/low_astronaut_image.png" width="45%" />
<img src="irrelevant/lanczos_astronaur.png" width="45.9%" />
 <div align="left">
 <br> Porównanie rezultatów zwiększania rozdzielczości dla wszystkich zaimplementowanych metod klasycznych interpolacji: <br><br>
</div>
 <img src="irrelevant/all_interpolation_astronaut.png" width="92%" />
 <div align="left">
 <br> Przybliżone porównanie rezultatów dla wszystkich zaimplementowanych metod klasycznych:  <br><br>
</div>
<img src="irrelevant/o.o_astronaut.png" width="92%" />
<div align="left">
<br>Przetestowaliśmy wszystkie wymienione techniki dla: <br>
<br><li> Współczynników skalowania:  ×2</li><br>
</div>
<img src="irrelevant/scaling2.png" width="92%" />
<div align="left">
<br><li> Współczynników skalowania:  ×3</li><br>
</div>
<img src="irrelevant/sacaling3.png" width="92%" />
<div align="left">
<br><li>Współczynników skalowania:  ×4</li><br>
</div>
<img src="irrelevant/scaling4.png" width="92%" />
<div align="left">
<br><li>Współczynników skalowania:  ×8</li><br>
</div>
<img src="irrelevant/scaling8.png" width="92%" />
</div>

## Wyniki pomiarów
<p align="center">
<img src="irrelevant/AverageEPI.png" width="45%" />
<img src="irrelevant/averagePSNR.png" width="45%" />
<img src="irrelevant/AverageSSIM.png" width="45%" />
<img src="irrelevant/AverageTime.png" width="45%" />
<img src="irrelevant/final.png" width="90%" />
</p>
 <div align="left>
 
<br>1. PSNR
<br>Na podstawie otrzymanych wyników zauważyliśmy, że wraz ze wzrostem współczynnika skalowania wartość PSNR maleje dla wszystkich metod. Jest to spowodowane większą utratą informacji podczas zmniejszania rozdzielczości obrazu.

Najlepsze średnie wyniki otrzymaliśmy dla metody Lanczos, jednak różnice względem metody Bicubic były bardzo małe i nie przekraczały 0,1 dB. Najgorsze średnie wyniki uzyskaliśmy dla metody Nearest Neighbor.

<br>2. SSIM
<br>W przypadku SSIM również zauważyliśmy spadek wartości wraz ze wzrostem współczynnika skalowania.

Najlepiej wypadły metody Bicubic oraz Lanczos, których wyniki były bardzo zbliżone. Na podstawie otrzymanych wyników możemy stwierdzić, że te dwie metody lepiej zachowują strukturę obrazu oryginalnego niż pozostałe badane metody.

<br>3. EPI
<br>Za pomocą parametru EPI sprawdziliśmy, jak poszczególne metody radzą sobie z odwzorowaniem krawędzi. Największe różnice pomiędzy metodami zauważyliśmy przy większych współczynnikach skalowania.

Szczególnie słabo wypadła metoda Nearest Neighbor, dla której wartość EPI spadła z około 0,86 dla skali ×2 do około 0,23 dla skali ×8.

Najlepsze wyniki ponownie uzyskaliśmy dla metod Bicubic i Lanczos.

<br>4. Czas wykonania
<br>Zmierzyliśmy również czas wykonania każdej metody interpolacji. Najszybsze okazały się metody Nearest Neighbor oraz Bilinear, natomiast najwięcej czasu potrzebowała metoda Lanczos.

Dla skalowania ×4 otrzymaliśmy następujące średnie czasy:

Metoda	Czas wykonania [ms]
Nearest Neighbor	0,093
Bilinear	0,114
Bicubic	0,298
Lanczos	0,480
Zauważyliśmy, że metoda Lanczos potrzebuje około 61% więcej czasu niż Bicubic, mimo że różnica PSNR między nimi wynosi jedynie około 0,02 dB.

Należy pamiętać, że uzyskane czasy zależą od sprzętu, rozdzielczości obrazów oraz zastosowanej implementacji algorytmów.
</div>

## Podsumowanie
<div align="left">
<br>Wpływ rodzaju obrazu
<br>Wykorzystaliśmy zarówno standardowe obrazy testowe, jak i własne zdjęcia. Testy przeprowadziliśmy dla ponad 7 różnych obrazów testowych. Zauważyliśmy, że wyniki zależą również od rodzaju przetwarzanego obrazu. W przypadku obrazu zawierającego tekst oraz zdjęcia Hagia Sophia uzyskaliśmy znacznie niższe wartości PSNR niż w przypadku niektórych pozostałych obrazów.

Może to wynikać z występowania dużej liczby drobnych szczegółów i kontrastowych krawędzi, które są trudniejsze do odtworzenia za pomocą klasycznych metod interpolacji.

<br>Na podstawie wykonanych eksperymentów uważamy, że metoda Bicubic stanowi dobry kompromis pomiędzy jakością obrazu a czasem wykonania interpolacji.
Metoda Lanczos daje nieznacznie lepsze wyniki PSNR, jednak kosztem dłuższego czasu przetwarzania.
Zauważyliśmy również, że wraz ze wzrostem współczynnika skalowania żadna z badanych metod nie jest w stanie dokładnie odtworzyć wszystkich utraconych szczegółów obrazu.

Otrzymane wyniki wykorzystamy w dalszej części projektu do porównania klasycznych metod interpolacji z metodami wykorzystującymi sieci neuronowe. Pozwoli nam to sprawdzić, czy zastosowanie uczenia głębokiego rzeczywiście poprawia jakość rekonstruowanych obrazów oraz czy uzyskana poprawa jest warta dodatkowego czasu przetwarzania.
</div>

## Techniki Głębokiego Uczenia

W tej części projektu do zwiększania rozdzielczości obrazu zastosowaliśmy splotową sieć neuronową EDSR (Enhanced Deep Super-Resolution).
Ta sekcja zawiera testy wykonywane w ramach sprawozdania.

Wymiary HR są przycinane wyłącznie na prawej i dolnej krawędzi do najbliższej wielokrotności skali, aby wymiary LR i wynik EDSR można było porównać piksel po pikselu.
<div align="center">
<div align="left">
<br><li>EDSR dla współczynników skalowania x3:</li><br>
<img src="irrelevant/low_astronaut_image.png" width="45%" />
<img src="results_deep_learning/evaluation/astronaut_png_EDSR_x3_evaluation.png" width="45.9%" />
<br><li>EDSR dla współczynników skalowania x4:</li><br>
<img src="irrelevant/low_astronaut_image.png" width="45%" />
<img src="results_deep_learning/evaluation/astronaut_png_EDSR_x4_evaluation.png" width="45.9%" />
<br><li> zestawienie EDSR dla współczynników skalowania x3, x4:</li><br>
<img src="irrelevant/EDSRx3EDSRx4.png" width="90%" />
<img src="irrelevant/EDSRx4v2.png" width="90%" />
</div>
</div>

## Wyniki pomiarów

<p align="center">

<img src="irrelevant/EDSRAverageEPI.png" width="35%" />
<img src="irrelevant/EDSRaveragePSNR.png" width="35%" />
<img src="irrelevant/EDSRAverageSSIM.png" width="35%" />
<img src="irrelevant/EDSRAverageTime.png" width="35%" />
<img src="irrelevant/EDSRfinal.png" width="90%" />
</p>

## Podsumowanie

Na podstawie otrzymanych wyników zauważyliśmy, że podobnie jak w przypadku metod klasycznych, wraz ze wzrostem współczynnika skalowania maleją wartości PSNR, SSIM oraz EPI.

Dla skalowania ×3 otrzymaliśmy średnią wartość PSNR wynoszącą około 27,56 dB, natomiast dla skalowania ×4 około 26,09 dB. W przypadku SSIM wartość spadła z około 0,82 do 0,76, a w przypadku EPI z około 0,81 do 0,70.

Zauważyliśmy również, że wyniki zależą od rodzaju przetwarzanego obrazu. Najniższe wartości PSNR ponownie uzyskaliśmy dla obrazu zawierającego tekst oraz zdjęcia Hagia Sophia. Pomimo zastosowania sieci neuronowej odtworzenie drobnych szczegółów obrazu nadal stanowi problem.

Zmierzyliśmy również czas wykonania. Zauważyliśmy, że dla skalowania ×4 czas przetwarzania był krótszy niż dla skalowania ×3. Może to wynikać z mniejszej rozdzielczości obrazu wejściowego dla większego współczynnika skalowania.

## Porównanie wykorzystywanych metod klasycznych i maszynowych

W celu porównania metod klasycznych z metodą wykorzystującą uczenie głębokie zestawiliśmy otrzymane wyniki dla współczynników skalowania ×3 oraz ×4.

Na podstawie otrzymanych wyników zauważyliśmy, że metoda EDSR uzyskała najlepsze średnie wartości PSNR, SSIM oraz EPI dla obu badanych współczynników skalowania.

Dla skalowania ×3 różnica PSNR pomiędzy metodą EDSR a najlepszą pod tym względem metodą klasyczną Lanczos wynosiła około 0,75 dB, natomiast dla skalowania ×4 około 0,46 dB.

W przypadku SSIM oraz EPI również otrzymaliśmy lepsze wyniki dla metody EDSR. Na podstawie tych wyników możemy stwierdzić, że zastosowanie sieci neuronowej pozwala lepiej odwzorować strukturę oraz krawędzie obrazu oryginalnego.

Znacznie większe różnice zauważyliśmy w przypadku czasu wykonania. Metody klasyczne potrzebowały średnio ułamków milisekundy, natomiast metoda EDSR potrzebowała kilku sekund na przetworzenie obrazu. Należy jednak pamiętać, że uzyskane czasy zależą od sprzętu oraz sposobu przeprowadzenia pomiarów.

Na podstawie wykonanych eksperymentów uważamy, że metoda Bicubic stanowi dobry kompromis pomiędzy jakością obrazu a czasem wykonania. W przypadku gdy bardziej zależy nam na jakości obrazu niż na czasie jego przetwarzania, lepszym rozwiązaniem może być zastosowanie metody EDSR.

Zauważyliśmy również, że niezależnie od wykorzystanej metody wraz ze wzrostem współczynnika skalowania coraz trudniejsze jest odtworzenie utraconych szczegółów obrazu.

## Uwagi dotyczące użytkowania aplikacji

Obrazy, których rozdzielczość chcemy zwiększyć, należy umieścić w folderze `work_images/`. Ze względu na długi czas przetwarzania podczas testowania aplikacji zalecamy korzystanie z niewielkiej liczby obrazów.

Powiększone obrazy zapisywane są w folderze `results_deep_learning/upscaled_images/`. Jeżeli obraz powiększony wcześniej za pomocą tego samego modelu i współczynnika skalowania znajduje się już w folderze, aplikacja pomija jego ponowne przetwarzanie.

Obrazy wykorzystywane do pomiarów jakości znajdują się w folderze `images/`. Zbiór testowy można zmienić poprzez dodanie lub usunięcie plików z tego folderu.

W notatniku możemy zmieniać następujące parametry:

- `SCALE` – współczynnik skalowania obrazów docelowych,
- `EVAL_SCALES` – współczynniki skalowania wykorzystywane podczas testów,
- `MODEL_SCALES` – współczynniki skalowania pobieranych modeli EDSR.

Ze względu na złożoność obliczeniową sieci neuronowej wykonanie wszystkich testów może trwać kilka minut lub dłużej, w zależności od wykorzystywanego sprzętu.

## Źródła

• https://pyimagesearch.com/2024/04/29/unlocking-image-clarity-a-comprehensiveguide-to-super-resolution-techniques/

• https://pyimagesearch.com/2024/06/03/sharpen-your-vision-super-resolution-ofcctv-images-using-hugging-face-diffusers/
