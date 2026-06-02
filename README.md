import random
import sounddevice as sd
import scipy.io.wavfile as wav
import speech_recognition as sr
from googletrans import Translator

# Database kata per level
words_by_level = {
    "mudah": ["kucing", "anjing", "apel", "susu", "matahari"],
    "sedang": ["pisang", "sekolah", "teman", "jendela", "kuning"],
    "sulit": ["teknologi", "universitas", "informasi", "pengucapan", "imajinasi"]
}

# Setup mic
duration = 5
sample_rate = 16000
sd.default.device = 1

# === INTRO ===
print("=" * 50)
print("🎯 TEBAK & UCAP BAHASA SPANYOL 🇪🇸")
print("=" * 50)
print("📖 Aturan:")
print("   🔹 3 nyawa (❤️❤️❤️)")
print("   🔹 Benar = +100 poin")
print("   🔹 Salah = -25 poin & nyawa -1")
print("   🔹 3x salah = Game Over")
print("   🔹 Ucapin jawaban ke mic! 🎤")

# === PILIH LEVEL ===
print("\n📊 PILIH LEVEL:")
print("🟢 mudah  🟡 sedang  🔴 sulit")
level = input("👉 Pilih: ").lower().strip()

while level not in words_by_level:
    print("❌ Ga valid!")
    level = input("👉 Pilih lagi: ").lower().strip()

print(f"✅ Level: {level.upper()}")

# === GAME START ===
lives = 3
score = 0
words = words_by_level[level].copy()
random.shuffle(words)

while lives > 0 and len(words) > 0:
    word = words.pop(0)
    
    print(f"\n{'='*30}")
    print(f"🇮🇩 Kata: {word.upper()}")
    print(f"🎤 Ucapin Spanyol! (5 detik)...")
    
    # Terjemahin jawaban benar
    try:
        translator = Translator()
        correct = translator.translate(word, src='id', dest='es').text.lower()
    except:
        local = {"kucing":"gato","anjing":"perro","apel":"manzana","susu":"leche","matahari":"sol"}
        correct = local.get(word, word)
    
    # Rekam suara
    recording = sd.rec(int(duration * sample_rate), samplerate=sample_rate, channels=1, dtype="int16")
    sd.wait()
    wav.write("output.wav", sample_rate, recording)
    
    # Kenali suara
    recognizer = sr.Recognizer()
    try:
        with sr.AudioFile("output.wav") as source:
            audio = recognizer.record(source)
        user_text = recognizer.recognize_google(audio, language="id-ID").lower()
        print(f"🗣️ Kamu bilang: {user_text}")
        
        # Translate jawaban user ke Spanyol
        user_spanish = translator.translate(user_text, src='id', dest='es').text.lower()
        print(f"🇪🇸 Terjemahan: {user_spanish}")
        print(f"✅ Jawaban: {correct}")
        
        # Bandingin
        if user_spanish == correct:
            score += 100
            print(f"🎉 BENAR! +100 poin | Skor: {score}")
        else:
            score -= 25
            lives -= 1
            print(f"❌ SALAH! -25 poin | Skor: {score} | ❤️ Sisa: {lives}")
    except:
        score -= 25
        lives -= 1
        print(f"❌ Ga kedengeran! -25 poin | Skor: {score} | ❤️ Sisa: {lives}")

# === GAME OVER ===
print(f"\n{'='*30}")
print(f"🎮 GAME OVER!")
print(f"📊 Skor Akhir: {score}")
print(f"❤️ Sisa Nyawa: {lives}")

if score >= 300:
    print("⭐⭐⭐⭐⭐ EXCELENTE!")
elif score >= 200:
    print("⭐⭐⭐⭐ MUY BIEN!")
elif score >= 100:
    print("⭐⭐⭐ BIEN!")
elif score >= 0:
    print("⭐⭐ Lumayan!")
else:
    print("⭐ Minus, Latihan lagi ya!")

print("👋 Hasta luego!")
