Upscaling *docelowych* obrazów może trwać długo dlatego lepiej nie wrzucać więcej niż dwóch obrazu do folderu 'work_images', przynajmniej przy testowaniu.
-nie powinien robić upscalingu, jeśli w folderze 'results_deep_thinking/upscaled_images' istnieje już taki obraz z wykorzystanym modelem z taką samą skalą ( tl;dr ma tą samą nazwę, co ten, który próbuje utworzyć)

Żeby zmienić obrazy *testowane*, należy albo A) grzebać w kodzie lub B) wyrzucać/wrzucać je do folderu images (stamtąd je zaciąga)

Testy w notatniku z upscalingiem mogą trwać długo, ponieważ nawet mimo zmniejszonej rozdziałki obrazów testowych, przydałoby się użyć dwóch różnych skali modelu (np. x3 i x4) żeby mieć więcej danych, a upscaling 7 obrazów po 2 razy trwa długo (parę minut), w notatniku da się modyfikować użyte modele, zmieniając zmienne EVAL_SCALES, oraz MODEL_SCALES, oraz skalowanie obrazu *docelowego* zmienną SCALE.