# z0qpow 1.0.0h1 для HiveOS

Пакет для GPU-майнінгу z0 QPoW на основі офіційного Linux x86‑64 `z0-miner` 1.0.0. Майнер підключається до пулу z0 через QUIC/UDP. Пул виплачує Z0 на адресу, прив’язану до воркера. Вихідний код і ліцензійні повідомлення доступні в репозиторії z0 Network. [z0-Miner v1.0.0](https://github.com/z0-Network/z0-Miner/releases/tag/v1.0.0)

## Flight Sheet

Розмістіть `z0qpow-1.0.0h1.tar.gz` за прямою HTTPS-адресою, доступною з рига. Для встановлення через термінал скопіюйте архів на риг і виконайте `tar -xzf z0qpow-1.0.0h1.tar.gz -C /hive/miners/custom`. HiveOS використовує `h-config.sh`, `h-run.sh` та `h-stats.sh` з цієї папки. [Документація HiveOS](https://github.com/minershive/hiveos-linux/blob/master/hive/miners/custom/README.md)

| Поле | Значення |
|---|---|
| Coin | `Z0` |
| Wallet | Публічна адреса `z01…` або зареєстрований ID `z0w…` |
| Pool | `Configure in miner` |
| Miner | `Custom` |
| Miner name | `z0qpow` |
| Installation URL | Пряме посилання на `z0qpow-1.0.0h1.tar.gz` |
| Hash algorithm | `qpow` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` |
| Pool URL | `https://pool.z0.network` |

У полі Pool URL задається сайт пулу. Майнер отримує звідти адресу QUIC, відбиток сертифіката та токен. Для гаманця `z01…` пакет реєструє його на сайті пулу й додає до імені рига суфікс `-g0`, `-g1` тощо. Пул показує окремі воркери за однією виплатною адресою. [Сайт пулу z0](https://pool.z0.network/start)

## Вимоги та параметри

- HiveOS x86‑64, `glibc` 2.34 або новіша, Python 3.8 або новіший, Bash та `jq`. Підходить сучасний образ HiveOS на Ubuntu 22.04.
- NVIDIA CUDA потребує драйвера 580+ і доступної `libnvrtc.so.12` з NVRTC CUDA 12.x. Для RTX 5060 Ti використовуйте NVRTC 12.8 або новішу сумісну версію 12.x. Якщо бібліотека встановлена поза стандартним шляхом, задайте `nvrtc_dir=/шлях/до/lib64`. Для Vulkan потрібен драйвер зі встановленим Vulkan ICD. [Вимоги z0-Miner](https://github.com/z0-Network/z0-Miner/blob/v1.0.0/README.md)
- Режим `engine=auto` пробує CUDA, потім Vulkan (`wgpu`). Для змішаного NVIDIA/AMD-рига можна задати `engine=wgpu`, щоб вибрати карти через один список Vulkan. Режим CPU вмикається явно через `engine=cpu`.

Параметри **Extra config arguments** вводяться по одному на рядок. Наприклад:

```ini
engine=cuda
devices=0,1,2,3
tune=1
```

`devices=all` використовує доступні пристрої, які вибирає відповідний бекенд. Щоб перевірити індекси, запустіть у папці майнера `CUDA_DEVICE_ORDER=PCI_BUS_ID ./z0-miner devices`. `tune=1` вимірює типовий розмір GPU-пакета та сусідні значення в режимі z0-prefix. Пакет приймає новий розмір від приросту 3% і зберігає вибір у `batch-cache.json`. `tune=0` використовує типовий розмір. `gpu_batch=8388608` задає розмір вручну. Лог доступний у `/var/log/miner/z0qpow/z0qpow.log`.

Пакет запускає окремий воркер для кожної вибраної карти й бере його H/s та кількість прийнятих і відхилених шар із журналу. Для CUDA він також передає PCI-шини, коли список пристроїв збігається з `nvidia-smi`.

Щоб виміряти QPoW без з’єднання з пулом, запустіть:

```bash
./z0-miner benchmark --engine cuda --devices 0 --only-prefix --duration 15
```

Для Vulkan змініть `--engine cuda` на `--engine wgpu`. Спершу звільніть картку від поточного майнінгу, щоб порівняти результати за однакових умов.
