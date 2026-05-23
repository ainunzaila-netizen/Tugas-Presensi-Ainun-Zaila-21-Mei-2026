# ==========================================
# PROGRAM PRESENSI MAHASISWA
# Mata Kuliah : Kecerdasan Komputasional
# Konsep      : Decision Tree Sederhana (IF-ELSE)
# ==========================================

# Data mahasiswa menggunakan list/array
mahasiswa = [
    ["Andi", "Tinggi", "Lengkap"],
    ["Budi", "Rendah", "Tidak Lengkap"],
    ["Citra", "Tinggi", "Tidak Lengkap"],
    ["Deni", "Rendah", "Lengkap"]
]

# Tambahan 1 data mahasiswa baru
mahasiswa.append(["Baim", "Tinggi", "Lengkap"])

# Variabel rekap
jumlah_aktif = 0
jumlah_tidak_aktif = 0
disiplin = 0

print("=" * 50)
print("          DATA PRESENSI MAHASISWA")
print("=" * 50)

# Perulangan data mahasiswa
for data in mahasiswa:

    nama = data[0]
    kehadiran = data[1]
    tugas = data[2]

    # Decision Tree sederhana
    if kehadiran == "Tinggi":
        status = "Aktif"
        jumlah_aktif += 1
    else:
        status = "Tidak Aktif"
        jumlah_tidak_aktif += 1

    # Penentuan kategori mahasiswa
    if kehadiran == "Tinggi" and tugas == "Lengkap":
        keterangan = "Mahasiswa Disiplin"
        disiplin += 1

    elif kehadiran == "Tinggi" and tugas == "Tidak Lengkap":
        keterangan = "Kurang Rajin"

    else:
        keterangan = "Perlu Bimbingan"

    # Menampilkan output
    print("\n----------------------------------------")
    print("Nama        :", nama)
    print("Kehadiran   :", kehadiran)
    print("Tugas       :", tugas)
    print("Status      :", status)
    print("Keterangan  :", keterangan)

# ==========================================
# REKAP DATA
# ==========================================

print("\n" + "=" * 50)
print("                REKAP DATA")
print("=" * 50)

print("Jumlah Mahasiswa Aktif        :", jumlah_aktif)
print("Jumlah Mahasiswa Tidak Aktif  :", jumlah_tidak_aktif)
print("Jumlah Mahasiswa Disiplin     :", disiplin)

# ==========================================
# FITUR TAMBAHAN
# ==========================================

print("\nFitur Tambahan:")

if jumlah_aktif > jumlah_tidak_aktif:
    print("Mayoritas mahasiswa termasuk AKTIF")
else:
    print("Mayoritas mahasiswa termasuk TIDAK AKTIF")

print("\nProgram selesai dijalankan.")


## Hasil Output
<img width="728" height="769" alt="image" src="https://github.com/user-attachments/assets/26ec3b5c-fbb2-47aa-a5ed-515359d194d9" />
<img width="699" height="669" alt="image" src="https://github.com/user-attachments/assets/0eb6143d-7295-46a7-b17b-b986d363e051" />
