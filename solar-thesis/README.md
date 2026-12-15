# Estymacja promieniowania słonecznego z obrazów nieba (Folsom)

Kod do pracy inżynierskiej: przygotowanie danych Folsom, trzy modele (SUNSET CNN, ResNet-18 / MobileNetV3, CNN+LSTM), trening na GPU, porównanie z punktami odniesienia.

## Zawartość

| Plik | Co robi |
|---|---|
| `prepare_data.py` | Wczytuje CSV i zdjęcia, skaluje zdjęcia do 64×64 z maską koła, liczy GHI czystego nieba (pvlib), clear-sky index k (przycięty do 0–1,5), klasy nieba i podział train/val/test |
| `dataset.py` | Buduje próbki: 16 zdjęć z ostatnich 15 min + telemetria = k(t+h) |
| `models.py` | Trzy architektury (+ wariant MobileNetV3) |
| `train.py` | Trening jednego modelu dla jednego horyzontu, wybór najlepszej epoki po RMSE na walidacji |
| `evaluate.py` | Ocena na 2016: RMSE, MAE, MBE, nRMSE, forecast skill, ogółem i wg klasy nieba, wykresy, latencja |
| `run_all.ps1` / `run_all.sh` | Wszystkie modele, horyzonty 15 min, potem ocena |
| `tools/check_time_alignment.py` | Sprawdza, czy czas z nazwy pliku czy data modyfikacji lepiej pasuje do pomiarów GHI |

## 1. Co pobrać

**Środowisko (Windows lub Linux):**
1. Python 3.11 lub nowszy.
2. Aktualny sterownik karty NVIDIA.
3. W folderze projektu:
   ```
   python -m venv venv
   venv\Scripts\activate          # Windows
   source venv/bin/activate       # Linux
   ```
4. PyTorch z CUDA: wejdź na https://pytorch.org/get-started/locally/, wybierz Stable, swój system, Pip, Python i najnowszą wersję CUDA, skopiuj podaną komendę `pip install torch torchvision --index-url ...` i uruchom ją.
5. `pip install -r requirements.txt`
6. Sprawdzenie GPU: `python -c "import torch; print(torch.cuda.is_available(), torch.cuda.get_device_name(0))"` powinno wypisać `True NVIDIA GeForce "model karty"`.

**Dane Folsom** z https://zenodo.org/records/2826939:

| Plik | Rozmiar |
|---|---|
| Folsom_irradiance.csv | 76,5 MB |
| Folsom_weather.csv | 138,8 MB |
| Folsom_sky_images_2014.tar.bz2 | 13,8 GB |
| Folsom_sky_images_2015.tar.bz2 | 16,9 GB |
| Folsom_sky_images_2016.tar.bz2 | 18,6 GB |

## 2. Gdzie wrzucić

```
solar-thesis/                 <- folder z kodem
  data/
    raw/
      Folsom_irradiance.csv
      Folsom_weather.csv
      images_2014/            <- rozpakowane Folsom_sky_images_2014.tar.bz2
      images_2015/            <- rozpakowane Folsom_sky_images_2015.tar.bz2
      images_2016/            <- rozpakowane Folsom_sky_images_2016.tar.bz2
    processed/                <- utworzy prepare_data.py
  runs/                       <- utworzy train.py
  results/                    <- utworzy evaluate.py
```

Rozpakowanie (Windows 10/11 ma wbudowane `tar`, działa też w Linuxie):
```
mkdir data\raw\images_2014
tar -xjf Folsom_sky_images_2014.tar.bz2 -C data\raw\images_2014
mkdir data\raw\images_2016
tar -xjf Folsom_sky_images_2016.tar.bz2 -C data\raw\images_2016
```
Tak samo dla 2015 i 2016. Struktura podfolderów w środku nie ma znaczenia: skrypt szuka wszystkich plików .jpg i czyta czas z nazwy pliku. Użyj `tar` zamiast innych programów, bo zachowuje datę modyfikacji plików (potrzebna do opcji `--time-source mtime`).

## 3. Uruchomienie
**Na pobranych danych:**
```
python prepare_data.py                      # przygotowanie danych
python train.py --model sunset --horizon 15 --max-train 20000 --epochs 2   # szybki test
.\run_all.ps1                               # Windows; na Linuxie ./run_all.sh
```
Wyniki: `results/summary.md`, `results/metrics.csv`, `results/rmse_by_class_h*.png`.

## Ważne ustawienia

- **Okno wejściowe:** `--frames 16 --step 1` (16 zdjęć co minutę). Wariant do możliwego porównania: `--frames 8 --step 2`.
- **Rozdzielczość:** `prepare_data.py --img-size 128`, potem `train.py --img-size 128`.
- **Dane pogodowe:** `train.py --weather` dodaje kolumny z Folsom_weather.csv do wejścia.
- **Horyzont 15:** model dostaje historię k z ostatnich 15 min i uczy się **poprawki do smart persistence**: k(t+15) = k(t) + f(x). Na starcie treningu zwraca dokładnie smart persistence, więc każda poprawa to realny zysk z obrazów. Wyłączenie: `--no-residual`. Punkty odniesienia to persystencja i smart persistence; forecast skill liczony względem smart persistence.
- **Odniesienie na walidacji:** `train.py` na starcie wypisuje RMSE punktu odniesienia na walidacji, żeby od razu było widać, czy model jest od niego lepszy.
- **Podział:** test = 2016; walidacja = co 5. dzień (czas lokalny) z 2014–2015; reszta = trening.
- **Klasy nieba** (tylko do oceny): czyste, zachmurzone, zmienne, pośrednie, wyznaczane z k w oknie 15 min. Progi w `common.py`.
- **Batch:** domyślnie 128. Jeśli zabraknie pamięci GPU (głównie CNN+LSTM), użyj `--batch-size 64`.
- **Windows i błędy DataLoadera:** jeśli pojawią się błędy związane z procesami, użyj `--workers 0` (wolniej, ale zawsze działa).

