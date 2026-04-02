# Traffic Sign Detection and Recognition

## Problem
Yol nişanlarının avtomatik aşkarlanması və tanınması sürücülük təhlükəsizliyi üçün vacibdir. Bu layihənin məqsədi şəkillər və ya video axını üzərində yol nişanlarını real vaxtda müəyyən etmək və onları düzgün şəkildə təsnif etməkdir.

## Data
Layihədə yol nişanlarını əhatə edən dataset istifadə olunub (məsələn, GTSRB və ya oxşar datasetlər). Dataset müxtəlif işıqlandırma, bucaq və hava şəraitində çəkilmiş şəkillərdən ibarətdir.

## Nə etdim
- Data preprocessing (ölçü dəyişmə, normalizasiya, augmentasiya)
- YOLO modeli ilə obyekt aşkarlanması (detection)
- CNN modeli ilə yol nişanlarının təsnifatı (classification)
- Modelin train və validation proseslərinin qurulması
- Nəticələrin vizuallaşdırılması və qiymətləndirilməsi

## Nəticə
Model yol nişanlarını uğurla aşkarlayıb və yüksək dəqiqliklə təsnif edib. YOLO real vaxtda detection üçün effektiv işləyib, CNN isə nişanların növünü düzgün müəyyənləşdirib.
