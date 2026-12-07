# Technika obrazowa - Zwiększanie rozdzielczości obrazów
>  Założenia projektu:
> 1. Opracowanie funkcjonalności powiększania rozdzielczości obrazu korzystając z dostępnych narzędzi wykorzystujących techniki głęobkiego uczenia się
> 2. Porównanie technik głębokiego uczenia z klasycznymi technikami interpolacji

## Spis treści
* [Techniki Interpolacji](#Techniki_Interpolacji)
  * [Wyniki pomiarów](#Wyniki pomiarów)
  * [Podsumowanie](##Podsumowanie)
* [Techniki Głębokiego Uczenia](#Techniki Głębokiego Uczenia)
  * [Wyniki pomiarów](#Wyniki pomiarów)
  * [Podsumowanie dla Techniki Głębokiego Uczenia](#Podsumowanie  dla Techniki Głębokiego Uczenia)
* [Podsumowanie](#Podsumowanie)

## Techniki Interpolacji 
W tej części projektu zaimplementowaliśmy cztery klasyczne metody interpolacji obrazów: 
* Nearest Neighbor
* Bilinear
* Bicubic 
* Lanczos

<p align="center">
<img src="irrelevant/high_astronaut_image.png" width="45%" />
<img src="irrelevant/low_astronaut_image.png" width="45%" />
<img src="irrelevant/low_astronaut_image.png" width="45%" />
<img src="irrelevant/nearest_neighbor.png" width="45.9%" />
<img src="irrelevant/low_astronaut_image.png" width="45%" />
<img src="irrelevant/bilinear_interpolation.png" width="45.9%" />
<img src="irrelevant/low_astronaut_image.png" width="45%" />
<img src="irrelevant/bicubic_astronaut.png" width="45.9%" />
<img src="irrelevant/low_astronaut_image.png" width="45%" />
<img src="irrelevant/lanczos_astronaur.png" width="45.9%" />
<img src="irrelevant/o.o_astronaut.png" width="92%" />
<img src="irrelevant/all_interpolation_astronaut.png" width="92%" />
 Przetestowaliśmy je na siedmiu różnych obrazach dla:
* współczynników skalowania:  ×2
<img src="irrelevant/scaling2.png" width="92%" />
* współczynników skalowania:  ×3
<img src="irrelevant/sacaling3.png" width="92%" />
 * współczynników skalowania: ×4
<img src="irrelevant/scaling4.png" width="92%" />
 * współczynników skalowania: ×8
<img src="irrelevant/scaling8.png" width="92%" />
</p>

## Wyniki pomiarów
<p align="center">
<img src="irrelevant/averageEPI.png" width="45%" />
<img src="irrelevant/averagePSNR.png" width="45%" />
<img src="irrelevant/averageSSIM.png" width="45%" />
<img src="irrelevant/averageTime.png" width="45%" />
<img src="irrelevant/final.png" width="90%" />
</p>

## Podsumowanie
W tej części projektu zaimplementowaliśmy cztery klasyczne metody interpolacji obrazów: 
* Nearest Neighbor
* Bilinear, Bicubic oraz Lanczos. Przetestowaliśmy je na siedmiu różnych obrazach dla współczynników skalowania ×2, ×3, ×4 oraz ×8.

## Techniki Głębokiego Uczenia
## Wyniki pomiarów
## Podsumowanie

## Źródła

• https://pyimagesearch.com/2024/04/29/unlocking-image-clarity-a-comprehensiveguide-to-super-resolution-techniques/

• https://pyimagesearch.com/2024/06/03/sharpen-your-vision-super-resolution-ofcctv-images-using-hugging-face-diffusers/

## Notatki

Upscaling *docelowych* obrazów może trwać długo dlatego lepiej nie wrzucać więcej niż dwóch obrazu do folderu 'work_images', przynajmniej przy testowaniu.
-nie powinien robić upscalingu, jeśli w folderze 'results_deep_thinking/upscaled_images' istnieje już taki obraz z wykorzystanym modelem z taką samą skalą ( tl;dr ma tą samą nazwę, co ten, który próbuje utworzyć)

Żeby zmienić obrazy *testowane*, należy albo A) grzebać w kodzie lub B) wyrzucać/wrzucać je do folderu images (stamtąd je zaciąga)

Testy w notatniku z upscalingiem mogą trwać długo, ponieważ nawet mimo zmniejszonej rozdziałki obrazów testowych, przydałoby się użyć dwóch różnych skali modelu (np. x3 i x4) żeby mieć więcej danych, a upscaling 7 obrazów po 2 razy trwa długo (parę minut), w notatniku da się modyfikować użyte modele, zmieniając zmienne EVAL_SCALES, oraz MODEL_SCALES, oraz skalowanie obrazu *docelowego* zmienną SCALE.
