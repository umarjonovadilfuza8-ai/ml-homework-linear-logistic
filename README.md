- ML Homework: Linear & Logistic Regression from Scratch

Bu repository ikkita mashina o'rganish modelining kutubxonasiz (sklearn'siz),
faqat NumPy yordamida yozilgan gradient descent training loop'larini o'z ichiga oladi.

- 1. uyga_vazifa.ipynb — Logistic Regression (Titanic dataset)

- **Features:** Pclass, Sex, Age
- **Target:** Survived (0 yoki 1)
- **Preprocessing:** bo'sh qiymatlar olib tashlandi (dropna), Sex ustuni raqamga
  aylantirildi (male=0, female=1), StandardScaler bilan scaling qilindi
- **Model:** sigmoid funksiya, cross-entropy (log loss) cost function,
  gradient descent orqali w va b optimallashtirildi (1000 epoch)
- **Natija:** Accuracy = 78.85%

- 2. mustaqil_loyiha.ipynb — Linear Regression (Toshkent ijara uylari dataseti)

- **Feature:** maydon (m²)
- **Target:** narx (USD)
- **Model:** MSE (Mean Squared Error) cost function, gradient descent orqali
  w va b optimallashtirildi (1000 epoch)
- **Natija:** cost barqaror kamaydi, model o'rgandi

- Umumiy yondashuv

Ikkala modelda ham sklearn yoki boshqa tayyor ML kutubxonalari ishlatilmadi —
faqat NumPy bilan forward pass, cost function, gradient hisoblash va
parametrlarni yangilash qadamlari qo'lda yozildi.
