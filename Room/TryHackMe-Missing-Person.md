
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

#### Conclusion

Identifikasi lokasi mengarah pada Sirkuit Mandalika. Selanjutnya, saya perlu memastikan nama komersial lengkap sirkuit sesuai dengan pertanyaan challenge.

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
