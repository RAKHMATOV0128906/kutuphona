<script setup lang="ts">
const heroSlides = [
  {
    eyebrow: 'Ilm, xotira va kelajak',
    title: 'Kutubxonani yangi avlod tajribasiga aylantiramiz',
    text: 'Qulay qidiruv, boy fond, madaniy tadbirlar va raqamli xizmatlarni bitta sodda makonda jamlaydigan zamonaviy bosh sahifa.',
    stat: '120K+',
    label: 'raqamlashtirilgan sahifalar'
  },
  {
    eyebrow: 'Raqamli xizmatlar',
    title: "O'quvchi uchun tez, aniq va yo'naltiruvchi interfeys",
    text: "Kitob topish, yangiliklarni ko'rish, a'zo bo'lish va tadbirlarga yozilish jarayonlari bir necha bosishda hal bo'ladi.",
    stat: '24/7',
    label: 'onlayn katalogga kirish'
  },
  {
    eyebrow: 'Madaniy muhit',
    title: "Rasmiylikni saqlagan, ammo jonli ko'rinishga ega dizayn",
    text: "Kutubxona imijini sovuq emas, ishonchli va ilhomlantiruvchi tarzda ko'rsatadigan vizual til.",
    stat: '40+',
    label: "oylik ma'naviy tadbirlar"
  }
]

const featuredBooks = [
  { title: 'Navoiy asarlari', type: 'Mumtoz adabiyot', year: "2024 to'plam" },
  { title: 'Yoshlar uchun ilm', type: 'Ilmiy-ommabop', year: 'Yangi kelgan' },
  { title: 'Raqamli kutubxona', type: 'Elektron resurs', year: 'PDF va audio' }
]

const newsItems = [
  {
    title: 'Kitob haftaligi uchun maxsus dastur',
    text: 'Uchrashuvlar, taqdimotlar va yosh kitobxonlar uchun interaktiv sessiyalar bir haftalik formatda jamlangan.'
  },
  {
    title: "Elektron a'zolik soddalashtirildi",
    text: "Ro'yxatdan o'tish va xizmatlardan foydalanish uchun yo'riqnoma ancha qisqartirildi."
  },
  {
    title: 'Mahalliy tarix fondi yangilandi',
    text: 'Navoiy viloyati tarixi va madaniyatiga oid yangi materiallar alohida sahifada jamlandi.'
  }
]

const currentSlide = ref(0)

const nextSlide = () => {
  currentSlide.value = (currentSlide.value + 1) % heroSlides.length
}

const prevSlide = () => {
  currentSlide.value = (currentSlide.value - 1 + heroSlides.length) % heroSlides.length
}

let timer: ReturnType<typeof setInterval> | null = null

onMounted(() => {
  timer = setInterval(nextSlide, 5000)
})

onBeforeUnmount(() => {
  if (timer) clearInterval(timer)
})
</script>

<template>
  <div class="page-shell">
    <header class="topbar">
      <div class="brand">
        <div class="brand-mark">AKM</div>
        <div>
          <p class="brand-kicker">Navoiy viloyati</p>
          <h1>Navoiy Axborot-Kutubxona Markazi</h1>
        </div>
      </div>

      <nav class="nav">
        <a href="#about">Markaz haqida</a>
        <a href="#catalog">Katalog</a>
        <a href="#events">Tadbirlar</a>
        <a href="#contact">Bog'lanish</a>
      </nav>
    </header>

    <main>
      <section class="hero">
        <div class="hero-copy reveal">
          <p class="eyebrow">{{ heroSlides[currentSlide].eyebrow }}</p>
          <h2>{{ heroSlides[currentSlide].title }}</h2>
          <p class="hero-text">{{ heroSlides[currentSlide].text }}</p>

          <div class="hero-actions">
            <a class="btn btn-primary" href="#catalog">Elektron katalog</a>
            <a class="btn btn-secondary" href="#about">Markaz haqida</a>
          </div>

          <div class="hero-meta">
            <strong>{{ heroSlides[currentSlide].stat }}</strong>
            <span>{{ heroSlides[currentSlide].label }}</span>
          </div>
        </div>

        <div class="hero-visual reveal delay-1">
          <div class="orb orb-one" />
          <div class="orb orb-two" />

          <div class="slider-card">
            <div class="slider-head">
              <span>Haftaning markaziy yo'nalishi</span>
              <div class="slider-controls">
                <button type="button" aria-label="Oldingi slayd" @click="prevSlide">&lt;</button>
                <button type="button" aria-label="Keyingi slayd" @click="nextSlide">&gt;</button>
              </div>
            </div>

            <div class="slider-stage">
              <article
                v-for="(slide, index) in heroSlides"
                :key="slide.title"
                class="slide-panel"
                :class="{ active: index === currentSlide }"
              >
                <p>{{ slide.eyebrow }}</p>
                <h3>{{ slide.title }}</h3>
                <span>{{ slide.label }}</span>
              </article>
            </div>

            <div class="slider-dots">
              <button
                v-for="(slide, index) in heroSlides"
                :key="slide.eyebrow"
                type="button"
                :class="{ active: index === currentSlide }"
                :aria-label="`${index + 1}-slayd`"
                @click="currentSlide = index"
              />
            </div>
          </div>
        </div>
      </section>

      <section id="about" class="section grid-two">
        <div class="section-card warm reveal">
          <p class="section-label">Yangi yondashuv</p>
          <h3>Rasmiy portal emas, foydalanuvchiga yo'l ko'rsatuvchi makon</h3>
          <p>
            Bosh sahifa ko'p matnli bloklar o'rniga asosiy vazifalarni ajratib ko'rsatadi:
            kitob izlash, yangiliklarni ko'rish, tadbirlarni topish va onlayn xizmatlardan foydalanish.
          </p>
        </div>

        <div class="section-card dark reveal delay-1">
          <p class="section-label">Afzalliklar</p>
          <ul class="feature-list">
            <li>Ko'zni charchatmaydigan rang tizimi</li>
            <li>Telefon va desktop uchun moslashuvchan bloklar</li>
            <li>Yengil animatsiya bilan zamonaviy taassurot</li>
            <li>Qisqa matn va aniq CTA tugmalari</li>
          </ul>
        </div>
      </section>

      <section id="catalog" class="section">
        <div class="section-heading reveal">
          <p class="section-label">Katalog fokusida</p>
          <h3>Asosiy xizmatlarni bir qarashda tushuniladigan qilib joyladik</h3>
        </div>

        <div class="book-grid">
          <article v-for="book in featuredBooks" :key="book.title" class="book-card reveal">
            <p>{{ book.type }}</p>
            <h4>{{ book.title }}</h4>
            <span>{{ book.year }}</span>
          </article>
        </div>
      </section>

      <section id="events" class="section split-panel">
        <div class="panel-left reveal">
          <p class="section-label">Yangiliklar va tadbirlar</p>
          <h3>Statik e'lonlar o'rniga ritm beradigan kontent bloklari</h3>
          <p>
            Bu qism saytga jon bag'ishlaydi: eng muhim tadbirlar, yangi imkoniyatlar va fond
            yangilanishlari o'ziga xos kartochkalarda ko'rinadi.
          </p>
        </div>

        <div class="news-stack">
          <article v-for="item in newsItems" :key="item.title" class="news-card reveal delay-1">
            <h4>{{ item.title }}</h4>
            <p>{{ item.text }}</p>
          </article>
        </div>
      </section>

      <section id="contact" class="section contact-band reveal">
        <div>
          <p class="section-label">Bog'lanish</p>
          <h3>Oddiy, toza va ishonchli yakuniy blok</h3>
        </div>

        <a class="btn btn-primary" href="tel:+998000000000">Bog'lanish</a>
      </section>
    </main>
  </div>
</template>
