# How to Understand Instalation Flow

Kuncinya bukan menghafal setiap command, tetapi menghafal alur kerjanya.
#### A. Hafalkan pola 5 langkah
Untuk menambahkan repository pihak ketiga yang menggunakan GPG key, ingat urutan ini:
1. Prepare
   Siapkan direktori penyimpanan key dan dependency yang diperlukan.
    ```powershell
    mkdir -p /etc/apt/keyrings
    ```

2. Download
   Unduh public signing key dari sumber resmi vendor.
    ```powershell
    wget -O vendor.gpg https://example.com/key.gpg
    ```

3. Convert (jika diperlukan)
   Ubah key ke format keyring yang dibutuhkan APT.
    ```powershell
   gpg --dearmor vendor.key
   ```

4. Configure repository
   Buat file repository dan hubungkan dengan key menggunakan signed-by.
    ```powershell
   deb [signed-by=/etc/apt/keyrings/vendor.gpg] https://example.com/ubuntu jammy main
   ```

5. Update
   Perbarui package index.
   ```powershell
   apt update
   ```

Tidak semua repository membutuhkan langkah convert. Kalau vendor sudah menyediakan key dalam format .gpg atau .pgp yang sesuai, biasanya bisa langsung digunakan.

#### B. Pahami hubungan setiap langkah
Contoh pada lab Nginx dan MariaDB kamu:
| Komponen | Fungsinya|
| --- | --- |
| GPG public key | Memverifikasi keaslian repository |
| Keyring directory | Tempat menyimpan public key |
`signed-by`	| Menentukan key yang dipercaya untuk repository tertentu |
| `.list` |	Menentukan alamat repository |
| `apt update` | Mengambil informasi paket dari repository |

Jadi, jangan menghafal command satu per satu. Pahami bahwa APT harus mengetahui repository mana yang digunakan dan key mana yang memverifikasi repository tersebut.

#### C. Kalau menggunakan Ansible, pola task-nya juga sama
Kamu bisa mengingat urutannya seperti ini:
tasks:

1. Prepare directory
    
    ```yml
    - name: Create keyring directory
        file:
          path: /etc/apt/keyrings
          state: directory
          mode: '0755'
    ```
2. Download key
    ```yml
    - name: Download signing key
        get_url:
          url: https://example.com/key.gpg
          dest: /etc/apt/keyrings/vendor.gpg
          mode: '0644'
    ```
3. Configure repository
    ```yml
    - name: Add repository
        template:
        src: vendor.list.j2
        dest: /etc/apt/sources.list.d/vendor.list
    ```

4. Update repository
    ```yml
    - name: Update apt cache
        apt:
        update_cache: true
    ```

Perhatikan bahwa file, get_url, template, dan apt adalah modul yang perlu kamu kenali. Kamu tidak harus menghafal seluruh parameternya.

#### D. Cara melatihnya agar terbiasa
Saya sarankan setiap kali menemukan konfigurasi baru, buat catatan dengan format seperti ini:

| Pertanyaan | Jawaban |
| --- | --- |
| Tujuan? |	Menambahkan repository pihak ketiga |
| Prasyarat? |	Public signing key |
| Urutan?	| Prepare → Download → Convert → Configure → Update |
| Modul Ansible? |	file, get_url, command, template, apt |
| Verifikasi? |	apt update, apt-cache policy |

## Error
```powershell
TASK [The Nginx service is started and enabled] ****************************************************************************************************
fatal: [pod-aqmal101-managed2]: FAILED! => {"changed": false, "msg": "Unable to start service nginx: Job for nginx.service failed because the control process exited with error code.\nSee \"systemctl status nginx.service\" and \"journalctl -xeu nginx.service\" for details.\n"}
fatal: [pod-aqmal101-managed1]: FAILED! => {"changed": false, "msg": "Unable to start service nginx: Job for nginx.service failed because the control process exited with error code.\nSee \"systemctl status nginx.service\" and \"journalctl -xeu nginx.service\" for details.\n"}

PLAY RECAP *****************************************************************************************************
pod-aqmal101-managed1      : ok=11   changed=2    unreachable=0    failed=1    skipped=0    rescued=0    ignored=0
pod-aqmal101-managed2      : ok=11   changed=2    unreachable=0    failed=1    skipped=0    rescued=0    ignored=0

student@pod-aqmal101-controller:~/quiz-3$ ansible webservers -m command -a "systemctl status nginx.service"
pod-aqmal101-managed2 | FAILED | rc=3 >>
× nginx.service - nginx - high performance web server
     Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)
     Active: failed (Result: exit-code) since Mon 2026-12-28 14:10:29 UTC; 1min 18s ago
       Docs: https://nginx.org/en/docs/
    Process: 16950 ExecStart=/usr/sbin/nginx -c ${CONFFILE} (code=exited, status=1/FAILURE)
        CPU: 79msnon-zero return code
pod-aqmal101-managed1 | FAILED | rc=3 >>
× nginx.service - nginx - high performance web server
     Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)
     Active: failed (Result: exit-code) since Mon 2026-12-28 14:10:29 UTC; 1min 18s ago
       Docs: https://nginx.org/en/docs/
    Process: 15740 ExecStart=/usr/sbin/nginx -c ${CONFFILE} (code=exited, status=1/FAILURE)
        CPU: 121msnon-zero return code
```