
# TryHackMe - Missing Person

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red?logo=tryhackme)
![Category](https://img.shields.io/badge/Category-OSINT-blue)
![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)

## Introduction

Repository ini berisi dokumentasi proses investigasi dan pembelajaran saya dalam menyelesaikan room **Missing Person** di TryHackMe.

Room ini menghadirkan skenario investigasi seseorang yang pergi berlibur pada tahun 2025 dan membagikan beberapa foto perjalanannya. Namun, setelah itu ia tidak lagi dapat dihubungi.

Dalam investigasi ini, saya diminta menganalisis berbagai petunjuk digital yang tersedia untuk membantu mengidentifikasi informasi terkait perjalanan orang tersebut.

Dokumentasi ini mencakup proses investigasi, metode yang digunakan, tools pendukung, serta temuan dari setiap tahapan.

---

## Task 1 - OSINT

### Question 1: What is the commercial name of this circuit?

#### Obeservasi dan Analisis

Saat pertama kali membuka foto yang diberikan, saya langsung mengenali beberapa elemen visual, terutama logo dan tulisan Pertamina yang terlihat di sekitar area sirkuit. Selain itu, terlihat lintasan balap motor beserta beberapa motor yang sedang berada di lintasan.

Berdasarkan petunjuk tersebut, saya langsung menduga bahwa foto tersebut diambil di Sirkuit MotoGP Mandalika, Indonesia.

#### Verivikasi menggunakan Google lens

Untuk memastikan dugaan awal tersebut, saya menggunakan fitur *reverse image search* melalui Google Lens.

Hasil pencarian menampilkan kecocokan visual dengan gambar-gambar yang berkaitan dengan Sirkuit Mandalika. Kesamaan elemen visual, seperti branding Pertamina dan karakteristik lintasan balap, memperkuat identifikasi awal saya.

Dengan demikian, dugaan bahwa foto tersebut berasal dari Sirkuit Mandalika mendapatkan konfirmasi melalui pencarian gambar terbalik menggunakan Google Lens.

![Google Lens Search Results](https://github.com/nifa4/TryHackMe-Room-Portofolio/blob/main/Cuplikan%20layar%202026-12-09%20191339.png?raw=true)

#### Answer

> **Pertamina Mandalika International Street Circuit**

#### Conclusion

Identifikasi lokasi mengarah pada Sirkuit Mandalika. Selanjutnya, saya perlu memastikan nama komersial lengkap sirkuit sesuai dengan pertanyaan challenge.

---

### Question 2: When did the event take place?

#### Investigation Process

Setelah berhasil mengidentifikasi lokasi sirkuit, saya melanjutkan investigasi untuk mengetahui tanggal penyelenggaraan event MotoGP tersebut.

Saya melakukan pencarian melalui Google Search menggunakan kata kunci:

`kapan motogp 2025 mandalika dilaksanakan?`

Berdasarkan hasil pencarian, saya menemukan informasi bahwa rangkaian **MotoGP Mandalika 2025 (Pertamina Grand Prix of Indonesia 2025)** berlangsung pada tanggal **3–5 Oktober 2025**.

Hasil pencarian juga menunjukkan bahwa balapan utama diselenggarakan pada Minggu, 5 Oktober 2025.

![Google Search Results - MotoGP Mandalika 2025](https://raw.githubusercontent.com/nifa4/TryHackMe-Room-Portofolio/main/Cuplikan%20layar%202026-12-09%20202858.png)

#### Conclusion

Berdasarkan informasi yang ditemukan, rangkaian event MotoGP Mandalika 2025 berlangsung pada **3–5 Oktober 2025**.

#### Final Answer

> **03-05/10/2025**

---

### Question 3: He told me he ate delicious Mexican food. What is the name of the restaurant?

#### Investigation Process

Pada tahap ini, saya menggunakan **Google Lens** untuk melakukan reverse image search terhadap foto yang diberikan.

Saya mengunggah gambar tersebut ke Google Lens untuk mencari kecocokan visual dengan gambar lain yang tersedia di internet.

Dari hasil pencarian, saya menemukan kecocokan yang mengarah pada sebuah restoran Meksiko bernama **Cantina Mexicana**.

Berdasarkan hasil tersebut, saya mengidentifikasi restoran tersebut sebagai tempat yang dimaksud dalam pertanyaan.

#### Evidence

![Google Lens Results - Cantina Mexicana](https://raw.githubusercontent.com/nifa4/TryHackMe-Room-Portofolio/main/Cuplikan%20layar%202026-12-09%20204333.png)

*Figure 3. Google Lens reverse image search results identifying Cantina Mexicana.*

#### Conclusion

Hasil reverse image search menggunakan Google Lens mengarah pada restoran Cantina Mexicana.

#### Final Answer

> **Cantina Mexicana**

---

## Tools Used

- Google Lens - Reverse Image Search
- Google Search - Information Verification

---

## Key Takeaways

- Recognizing visual clues from photographs.
- Using reverse image search for OSINT investigations.
- Identifying locations through visual evidence.
- Verifying initial assumptions using external sources.

---

## Disclaimer

This repository is created for educational purposes as part of my cybersecurity learning journey.

All investigation activities are conducted within the scope of the TryHackMe training environment. Sensitive personal information is excluded from public documentation.

---

**Room:** [TryHackMe - Missing Person](https://tryhackme.com/room/missingperson)

*Learn. Investigate. Document. Improve.*
