# Satoshi Miner v3.0 — Petunjuk Linux

## Persiapan

```bash
# 1. Clone atau masuk ke folder miner
cd SatMiner

# 2. Install dependensi
pip install -r requirements.txt

# 3. Compile C extension (opsional, untuk akselerasi CPU)
python setup.py build_ext --inplace

# 4. Install CUDA (jika punya GPU NVIDIA)
pip install numba
```

## Konfigurasi

Isi **private key** kamu di `config.yaml`:

```yaml
private_key: "0xAAAAAAAA...."   # ganti dengan kunci kamu
```

Atau gunakan environment variable (lebih aman):

```bash
export PRIVATE_KEY="0xAAAAAAAA...."
```

Atur solver (cpu/gpu) di `config.yaml`:

```yaml
solver: gpu       # gunakan GPU (NVIDIA CUDA)
# solver: cpu     # gunakan CPU
```

## Menjalankan

### Mode Headless (tanpa GUI — untuk VPS/terminal)

```bash
# Pakai private key dari config.yaml
python satoshi_miner.py --headless

# Pakai private key dari env var
env PRIVATE_KEY="0xAAAA...." python satoshi_miner.py --headless
```

### CPU vs GPU

| Solver | Perkiraan Hashrate |
|--------|-------------------|
| CPU (64 core) | ~12 MH/s |
| GPU RTX 5090 | ~430 MH/s |

### Opsi

- `--headless` / `-H` : jalankan tanpa GUI (CLI mode)
- `dry_run: true` di `config.yaml` : uji coba tanpa broadcast (tidak pakai gas)

## Catatan

- Pastikan wallet punya BNB untuk gas fee
- Untuk GPU, driver NVIDIA + CUDA toolkit harus terinstall
- Tekan `Ctrl+C` untuk menghentikan miner
