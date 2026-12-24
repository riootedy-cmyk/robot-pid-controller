# Robot PID Controller

## Identitas Praktikan
- Nama: Rio Tedy Adhyaksa Situmorang
- NIM: 4222411002
- Kelas: Robotika Malam A
- GitHub: riootedy-cmyk

## Deskripsi
Implementasi algoritma PID Controller menggunakan Python untuk praktikum VCS dan CI/CD bidang robotika.

## Fitur
- Proportional (P), Integral (I), Derivative (D)
- Anti-Windup
- Reset Integral
- Validasi dt
- Unit Testing
- GitHub Actions CI

## Teknologi
Python 3, Git, GitHub, GitHub Actions, unittest.

## Menjalankan Program
```bash
python3 src/pid_controller.py
```

## Menjalankan Unit Test
```bash
python3 -m unittest discover -s tests -v
```

## Hasil Pengujian
Enam unit test berhasil dijalankan dengan status PASS.

## Author
Rio Tedy Adhyaksa Situmorang

NIM: 4222411002
Kelas: Robotika Malam A

## Alur Continuous Integration

GitHub Actions menjalankan pengujian otomatis ketika terjadi push ke branch main atau ketika Pull Request ditujukan ke branch main.

Tahapan CI:
1. Checkout repository.
2. Menyiapkan Python 3.11.
3. Menjalankan unit test menggunakan unittest.
4. Memastikan seluruh pengujian berhasil.
