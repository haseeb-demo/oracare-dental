<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {
  title: 'Oracare Dental',
  category: 'Dental clinic',
  categories: ['Dental clinic'],
  address: 'shop no -3, Oracare Dental, Apartments, Faraz View, Block 13 Gulistan-e-Johar, Karachi, 75290, Pakistan',
  complete_address: {
    borough: 'Block 13 Gulistan-e-Johar',
    street: 'shop no -3, Apartments, Faraz View',
    city: 'Karachi',
    postal_code: '75290',
    state: '',
    country: 'PK'
  },
  phone: '+92 309 9073663',
  latitude: 24.910296,
  longitude: 67.1291596,
  review_count: 26,
  review_rating: 5,
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLedCQmGn6BaoPJB9dOk488mAtPbuPJrBkwECtdw9Rb7WYFb5TSCwTPCFr1-UXRC_JkjUJz_2LxGoGy5fzGW_xk3bZKB4Tsx1nfWMiQS_SSbYt0Ubp1fUvh_jhlMdObfog-yaBH8V4zi1ZcR=w408-h725-k-no',
  open_hours: {
    Monday: ['4–10:30 PM'],
    Tuesday: ['4–10:30 PM'],
    Wednesday: ['4–10:30 PM'],
    Thursday: ['4–10:30 PM'],
    Friday: ['5–10:30 PM'],
    Saturday: ['4–10:30 PM'],
    Sunday: ['Closed']
  },
  user_reviews: [
    {
      Name: 'Gaming BoY',
      Rating: 5,
      Description: '"I highly recommend Oracare Dental Clinic! My mother recently underwent a major dental treatment here, which included a root canal and 13 dental crowns. We were initially very anxious about such an extensive procedure, but the dentist Dr S.M Talha Pervez and the entire team handled everything with absolute perfection and care."',
      When: '6 months ago',
      published_at: '2026-05-25T17:26:17.482428Z'
    },
    {
      Name: 'Zeeshan',
      Rating: 5,
      Description: 'I had a wonderful experience at oracare dental clinic. My son recently underwent a tooth extraction, and the entire experience was smooth and comfortable. Highly recommended!',
      When: '3 weeks ago',
      published_at: '2026-11-12T17:35:32.716321Z'
    },
    {
      Name: 'Farhat Sultana',
      Rating: 5,
      Description: "Dr. Talha was extremely kind, humble, generous, and professional. He performed a root canal treatment, replaced my old dental bridges, and gave me a complete smile makeover for both my upper and lower teeth.",
      When: 'a month ago',
      published_at: '2026-11-05T20:06:11.927635Z'
    }
  ]
})

useSeoMeta({
  title: 'Oracare Dental | Dental clinic in Karachi',
  description: 'Professional dental care in Gulistan-e-Johar, Karachi. Expert treatments including root canals, crowns, extractions, and smile makeovers with Dr. S.M Talha Pervez.',
  ogTitle: 'Oracare Dental | Dental clinic in Karachi',
  ogDescription: 'Professional dental care in Gulistan-e-Johar, Karachi. Expert treatments including root canals, crowns, extractions, and smile makeovers.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Oracare Dental | Dental clinic in Karachi',
  twitterDescription: 'Professional dental care in Gulistan-e-Johar, Karachi. Expert treatments including root canals, crowns, extractions, and smile makeovers.'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

useSchemaOrg([
  defineWebPage({
    name: 'Oracare Dental Homepage'
  }),
  defineWebSite({
    name: 'Oracare Dental'
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: 'Oracare Dental',
    image: b.value?.thumbnail || '',
    telephone: b.value?.phone || '',
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || 'Karachi',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude || 24.910296,
      longitude: b.value?.longitude || 67.1291596
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: b.value?.review_rating || 5,
      reviewCount: b.value?.review_count || 26
    }
  })
])

const mobileMenuOpen = ref(false)
const currentDay = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const todayIndex = new Date().getDay()
  currentDay.value = days[todayIndex]
})

const contactName = ref('')
const contactEmail = ref('')
const contactPhone = ref('')
const contactMessage = ref('')
const honeypot = ref('')
const formStatus = ref<'idle' | 'success'>('idle')

function handleContactSubmit() {
  if (honeypot.value) {
    formStatus.value = 'success'
    return
  }

  const name = contactName.value.trim()
  const email = contactEmail.value.trim()
  const phone = contactPhone.value.trim()
  const message = contactMessage.value.trim()

  if (!name || !email || !message) return

  const recipient = 'info@oracaredental.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

const servicesList = [
  {
    title: 'Root Canal Treatment',
    description: 'Advanced, virtually painless root canal procedures performed with precision and care to save damaged teeth.',
    icon: 'i-lucide-activity'
  },
  {
    title: 'Dental Crowns & Bridges',
    description: 'Durable, premium crowns and restoration bridges designed to restore full chewing function and natural aesthetics.',
    icon: 'i-lucide-shield-check'
  },
  {
    title: 'Tooth Extractions',
    description: 'Safe, comfortable, and smooth tooth extractions performed with utmost patience, ideal for patients of all ages.',
    icon: 'i-lucide-stethoscope'
  },
  {
    title: 'Smile Makeovers',
    description: 'Comprehensive restorative and aesthetic treatments tailored to give you back a confident, radiant smile.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Pediatric Dental Care',
    description: 'Gentle, child-friendly dental care ensuring young patients feel safe, relaxed, and comfortable during visits.',
    icon: 'i-lucide-smile'
  },
  {
    title: 'General Consultations',
    description: 'Thorough examinations, hygiene maintenance, and professional guidance for lifelong oral health.',
    icon: 'i-lucide-clipboard-check'
  }
]

const galleryImages = computed(() => {
  const imgs = []
  if (b.value?.thumbnail) imgs.push(b.value.thumbnail)
  if (Array.isArray(b.value?.images)) {
    for (const img of b.value.images) {
      if (img) imgs.push(img)
    }
  }
  if (Array.isArray(b.value?.user_reviews)) {
    for (const rev of b.value.user_reviews) {
      if (Array.isArray(rev?.Images)) {
        for (const img of rev.Images) {
          if (img) imgs.push(img)
        }
      }
    }
  }
  return imgs.slice(0, 9)
})

const faqs = [
  {
    question: 'Where is Oracare Dental located?',
    answer: 'We are located at shop no -3, Apartments, Faraz View, Block 13 Gulistan-e-Johar, Karachi, 75290, Pakistan.'
  },
  {
    question: 'What are your operating hours?',
    answer: 'We are open Monday through Thursday from 4:00 PM to 10:30 PM, Friday from 5:00 PM to 10:30 PM, and Saturday from 4:00 PM to 10:30 PM. We are closed on Sundays.'
  },
  {
    question: 'How can I book an appointment?',
    answer: 'You can easily reach us by phone at +92 309 9073663 or by filling out the contact form on this page to start an email inquiry.'
  },
  {
    question: 'Do you treat children?',
    answer: 'Yes, we provide gentle, patient, and comfortable dental care specifically tailored for children, such as smooth tooth extractions.'
  },
  {
    question: 'What major treatments do you offer?',
    answer: 'We specialize in root canal treatments, dental crowns, dental bridges, smile makeovers, tooth extractions, and general oral healthcare.'
  }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 antialiased selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #ecfeff; --brand-ink: #164e63;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-neutral-900">
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-neutral-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-xl shadow-xs">
            O
          </div>
          <div>
            <span class="font-bold text-lg tracking-tight block text-neutral-900">{{ b?.title || 'Oracare Dental' }}</span>
            <span class="text-xs text-neutral-500 block font-medium">{{ b?.category || 'Dental Clinic' }}</span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#gallery" class="hover:text-(--brand) transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a 
            :href="b?.phone ? `tel:${b.phone}` : '#contact'" 
            class="inline-flex items-center justify-center px-4 py-2.5 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-all"
          >
            <UIcon name="i-lucide-phone" class="size-4 mr-2" />
            {{ b?.phone || 'Contact Us' }}
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2.5 rounded-lg text-neutral-700 hover:bg-neutral-100"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu"
        class="md:hidden border-b border-neutral-200 bg-white px-4 py-6 space-y-4 shadow-lg"
      >
        <nav class="flex flex-col space-y-3 text-base font-medium text-neutral-700">
          <a href="#about" @click="mobileMenuOpen = false" class="py-2 px-3 rounded-md hover:bg-neutral-50">About</a>
          <a href="#services" @click="mobileMenuOpen = false" class="py-2 px-3 rounded-md hover:bg-neutral-50">Services</a>
          <a href="#gallery" @click="mobileMenuOpen = false" class="py-2 px-3 rounded-md hover:bg-neutral-50">Gallery</a>
          <a href="#reviews" @click="mobileMenuOpen = false" class="py-2 px-3 rounded-md hover:bg-neutral-50">Reviews</a>
          <a href="#hours" @click="mobileMenuOpen = false" class="py-2 px-3 rounded-md hover:bg-neutral-50">Hours</a>
          <a href="#location" @click="mobileMenuOpen = false" class="py-2 px-3 rounded-md hover:bg-neutral-50">Location</a>
          <a href="#faq" @click="mobileMenuOpen = false" class="py-2 px-3 rounded-md hover:bg-neutral-50">FAQ</a>
        </nav>
        <div class="pt-4 border-t border-neutral-100 flex flex-col gap-3">
          <a 
            :href="b?.phone ? `tel:${b.phone}` : '#contact'" 
            @click="mobileMenuOpen = false"
            class="flex items-center justify-center w-full px-4 py-3 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs"
          >
            <UIcon name="i-lucide-phone" class="size-4 mr-2" />
            {{ b?.phone || 'Contact Us' }}
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 md:py-28 overflow-hidden bg-gradient-to-b from-neutral-50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-star" class="size-3.5 text-amber-500 fill-amber-500" />
                <span>{{ b?.review_rating || 5 }}.0 Rating ({{ b?.review_count || 26 }} verified reviews)</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-neutral-900 text-balance leading-tight">
                Advanced, Caring Dentistry in Gulistan-e-Johar, Karachi
              </h1>
              
              <p class="text-lg sm:text-xl text-neutral-600 text-pretty max-w-2xl">
                Welcome to <strong class="text-neutral-900">{{ b?.title || 'Oracare Dental' }}</strong>. Led by expert dental professionals like Dr. S.M Talha Pervez, we deliver top-notch root canals, crown restorations, extractions, and complete smile makeovers with absolute precision and care.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a 
                  :href="b?.phone ? `tel:${b.phone}` : '#contact'"
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-md transition-all"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5 mr-2" />
                  Call {{ b?.phone || 'Us Now' }}
                </a>
                <a 
                  href="#contact"
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-semibold text-neutral-700 bg-white border border-neutral-300 hover:bg-neutral-50 transition-all"
                >
                  Send Enquiry
                </a>
              </div>

              <div class="pt-6 border-t border-neutral-200/80 grid grid-cols-2 sm:grid-cols-3 gap-6 text-sm text-neutral-600">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0" />
                  <span>{{ b?.complete_address?.borough || 'Gulistan-e-Johar, Karachi' }}</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-5 text-(--brand) shrink-0" />
                  <span>Mon - Sat Open</span>
                </div>
                <div class="flex items-center gap-2 col-span-2 sm:col-span-1">
                  <UIcon name="i-lucide-shield-check" class="size-5 text-(--brand) shrink-0" />
                  <span>Painless & Safe</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-gradient-to-tr from-(--brand)/20 to-transparent rounded-3xl blur-2xl -z-10"></div>
                <div class="rounded-2xl overflow-hidden shadow-2xl border border-neutral-200 bg-neutral-100 aspect-[4/5]">
                  <img 
                    v-if="b?.thumbnail" 
                    :src="b.thumbnail" 
                    alt="Oracare Dental Clinic" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex items-center justify-center text-neutral-400 bg-neutral-100">
                    <UIcon name="i-lucide-stethoscope" class="size-16 text-(--brand)" />
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-neutral-900 text-white py-8 border-y border-neutral-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
            <div>
              <div class="text-3xl sm:text-4xl font-bold text-cyan-400 mb-1">5.0★</div>
              <div class="text-xs sm:text-sm text-neutral-400">Patient Satisfaction Rating</div>
            </div>
            <div>
              <div class="text-3xl sm:text-4xl font-bold text-white mb-1">{{ b?.review_count || 26 }}+</div>
              <div class="text-xs sm:text-sm text-neutral-400">Verified Google Reviews</div>
            </div>
            <div>
              <div class="text-3xl sm:text-4xl font-bold text-cyan-400 mb-1">Expert</div>
              <div class="text-xs sm:text-sm text-neutral-400">Professional Care & Hygiene</div>
            </div>
            <div>
              <div class="text-3xl sm:text-4xl font-bold text-white mb-1">Karachi</div>
              <div class="text-xs sm:text-sm text-neutral-400">Gulistan-e-Johar Block 13</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <span class="text-sm font-semibold tracking-wider text-(--brand) uppercase">About the Clinic</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Absolute Precision and Care for Every Patient Smile
              </h2>
              <p class="text-neutral-600 text-base sm:text-lg leading-relaxed">
                Located in Faraz View, Block 13 Gulistan-e-Johar, Karachi, Oracare Dental is dedicated to providing top-tier dental treatments in a clean, hygienic, and welcoming environment. Reviewers consistently highlight our dedication, painless procedures, and exceptional results across major treatments like root canals and crown restorations.
              </p>
              <div class="space-y-3 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-neutral-700 font-medium">Expert dental care led by skilled practitioners like Dr. S.M Talha Pervez.</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-neutral-700 font-medium">Strict hygiene standards ensuring complete safety and comfort for adults and children.</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-neutral-700 font-medium">Painless, smooth procedures designed to eliminate anxiety and restore confidence.</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6 bg-neutral-50 p-8 sm:p-10 rounded-3xl border border-neutral-200">
              <h3 class="text-xl font-bold text-neutral-900 mb-6">Clinic Information</h3>
              <div class="space-y-4 text-sm text-neutral-700">
                <div class="flex items-start gap-3 pb-4 border-b border-neutral-200">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <span class="font-semibold block text-neutral-900">Address</span>
                    <span>{{ b?.address || 'shop no -3, Oracare Dental, Apartments, Faraz View, Block 13 Gulistan-e-Johar, Karachi, 75290, Pakistan' }}</span>
                  </div>
                </div>
                <div class="flex items-start gap-3 pb-4 border-b border-neutral-200">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <span class="font-semibold block text-neutral-900">Phone</span>
                    <a :href="b?.phone ? `tel:${b.phone}` : '#contact'" class="text-(--brand) hover:underline font-medium">
                      {{ b?.phone || '+92 309 9073663' }}
                    </a>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-clock" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <span class="font-semibold block text-neutral-900">Operating Hours</span>
                    <span class="text-neutral-600">Mon-Thu: 4–10:30 PM | Fri: 5–10:30 PM | Sat: 4–10:30 PM</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings -->
      <section id="services" class="py-20 md:py-28 bg-neutral-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="text-sm font-semibold tracking-wider text-(--brand) uppercase">Our Expertise</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Professional Dental Treatments
            </h2>
            <p class="text-neutral-600 text-base sm:text-lg">
              From routine checkups and extractions to extensive crown restorations and root canals, our clinic delivers top-tier dental solutions.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(service, idx) in servicesList" 
              :key="idx"
              class="bg-white p-8 rounded-2xl border border-neutral-200 shadow-xs hover:shadow-md transition-all flex flex-col justify-between"
            >
              <div>
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon :name="service.icon" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-neutral-900 mb-3">{{ service.title }}</h3>
                <p class="text-neutral-600 text-sm leading-relaxed">{{ service.description }}</p>
              </div>
              <div class="pt-6 mt-6 border-t border-neutral-100">
                <a 
                  :href="b?.phone ? `tel:${b.phone}` : '#contact'"
                  class="inline-flex items-center text-sm font-semibold text-(--brand) hover:text-(--brand-dark)"
                >
                  <span>Enquire about treatment</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4 ml-1.5" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" id="gallery" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="text-sm font-semibold tracking-wider text-(--brand) uppercase">Clinic & Patient Gallery</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Visual Highlights & Smiles
            </h2>
            <p class="text-neutral-600 text-base sm:text-lg">
              Explore actual photos from our dental practice and patient procedures.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx" 
              class="rounded-2xl overflow-hidden shadow-sm border border-neutral-200 aspect-[4/3] bg-neutral-100"
            >
              <img 
                :src="img" 
                alt="Oracare Dental gallery photo" 
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us / Highlights -->
      <section class="py-20 md:py-28 bg-neutral-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-sm font-semibold tracking-wider text-cyan-400 uppercase">Why Choose Oracare Dental</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white">
                Trusted by Patients for Exceptional, Painless Dental Care
              </h2>
              <p class="text-neutral-300 text-base leading-relaxed">
                Reviewers consistently praise our welcoming environment, thorough explanations, and gentle approach, especially for complex procedures and pediatric care.
              </p>
              <div class="pt-4">
                <a 
                  :href="b?.phone ? `tel:${b.phone}` : '#contact'"
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-semibold text-neutral-900 bg-white hover:bg-neutral-100 shadow-md transition-all"
                >
                  <UIcon name="i-lucide-phone" class="size-5 mr-2 text-(--brand)" />
                  Speak With Us
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="bg-neutral-800/80 border border-neutral-700/80 p-6 rounded-2xl">
                <div class="size-10 rounded-xl bg-cyan-950 text-cyan-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-heart-handshake" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-white mb-2">Patient-Centric Care</h3>
                <p class="text-sm text-neutral-400 leading-relaxed">
                  Patients note feeling completely safe, comfortable, and well-cared for throughout extensive procedures.
                </p>
              </div>

              <div class="bg-neutral-800/80 border border-neutral-700/80 p-6 rounded-2xl">
                <div class="size-10 rounded-xl bg-cyan-950 text-cyan-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-sparkles" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-white mb-2">Top-Notch Hygiene</h3>
                <p class="text-sm text-neutral-400 leading-relaxed">
                  The clinic maintains pristine hygiene standards to ensure complete safety during every visit.
                </p>
              </div>

              <div class="bg-neutral-800/80 border border-neutral-700/80 p-6 rounded-2xl">
                <div class="size-10 rounded-xl bg-cyan-950 text-cyan-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-smile" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-white mb-2">Child-Friendly Dentistry</h3>
                <p class="text-sm text-neutral-400 leading-relaxed">
                  Specialized patience and gentle techniques for pediatric extractions and treatments.
                </p>
              </div>

              <div class="bg-neutral-800/80 border border-neutral-700/80 p-6 rounded-2xl">
                <div class="size-10 rounded-xl bg-cyan-950 text-cyan-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-shield-check" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-white mb-2">Painless Procedures</h3>
                <p class="text-sm text-neutral-400 leading-relaxed">
                  Expert administration of treatments ensuring smooth, virtually painless results.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand-soft) border-y border-cyan-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
            Ready to Restore Your Confident Smile?
          </h2>
          <p class="text-neutral-700 text-lg max-w-2xl mx-auto">
            Contact Oracare Dental today to schedule your consultation or discuss your treatment requirements with our expert team.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-2">
            <a 
              :href="b?.phone ? `tel:${b.phone}` : '#contact'"
              class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-md transition-all"
            >
              <UIcon name="i-lucide-phone" class="size-5 mr-2" />
              Call {{ b?.phone || '+92 309 9073663' }}
            </a>
            <a 
              href="#contact"
              class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-semibold text-(--brand-ink) bg-white border border-cyan-200 hover:bg-cyan-50 transition-all"
            >
              Send Enquiry Online
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-4">
              <span class="text-sm font-semibold tracking-wider text-(--brand) uppercase">Patient Feedback</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Selected Reviews
              </h2>
              <p class="text-neutral-600 text-base sm:text-lg">
                See what our patients have to say about their experiences at Oracare Dental.
              </p>
            </div>
            <div class="flex items-center gap-3 bg-neutral-50 px-5 py-3 rounded-2xl border border-neutral-200">
              <div class="text-3xl font-bold text-neutral-900">{{ b?.review_rating || 5 }}.0</div>
              <div>
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                </div>
                <span class="text-xs text-neutral-500 font-medium">{{ b?.review_count || 26 }} verified Google reviews</span>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(rev, idx) in (b?.user_reviews || [])" 
              :key="idx"
              class="bg-neutral-50 p-8 rounded-2xl border border-neutral-200 flex flex-col justify-between shadow-xs"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in (rev?.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                  </div>
                  <span class="text-xs text-neutral-400">{{ rev?.When || 'Recently' }}</span>
                </div>
                <p class="text-neutral-700 text-sm leading-relaxed italic">
                  {{ rev?.Description || rev?.text_original || '' }}
                </p>
              </div>

              <div class="pt-6 mt-6 border-t border-neutral-200/80 flex items-center gap-3">
                <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center shrink-0 text-sm">
                  {{ (rev?.Name || 'Patient').charAt(0).toUpperCase() }}
                </div>
                <div>
                  <span class="font-bold text-sm text-neutral-900 block">{{ rev?.Name || 'Verified Patient' }}</span>
                  <span class="text-xs text-neutral-500 block">Google Review</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 md:py-28 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto">
            <div class="text-center mb-16 space-y-4">
              <span class="text-sm font-semibold tracking-wider text-(--brand) uppercase">Schedule</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Opening Hours
              </h2>
              <p class="text-neutral-600 text-base sm:text-lg">
                Visit our clinic in Gulistan-e-Johar during our operating hours.
              </p>
            </div>

            <div class="bg-white rounded-3xl border border-neutral-200 shadow-xs overflow-hidden">
              <div class="divide-y divide-neutral-100">
                <div 
                  v-for="(times, day) in (b?.open_hours || {})" 
                  :key="day"
                  class="px-6 sm:px-8 py-4 flex items-center justify-between text-sm sm:text-base"
                  :class="{ 'bg-(--brand-soft)/50 font-semibold': currentDay === day }"
                >
                  <div class="flex items-center gap-3">
                    <span class="text-neutral-900">{{ day }}</span>
                    <span v-if="currentDay === day" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-medium">Today</span>
                  </div>
                  <div class="text-neutral-600">
                    <span v-if="Array.isArray(times)">{{ times.join(', ') }}</span>
                    <span v-else class="text-neutral-400">Closed</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-sm font-semibold tracking-wider text-(--brand) uppercase">Find Us</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Clinic Location & Directions
              </h2>
              <p class="text-neutral-600 text-base leading-relaxed">
                {{ b?.address || 'shop no -3, Oracare Dental, Apartments, Faraz View, Block 13 Gulistan-e-Johar, Karachi, 75290, Pakistan' }}
              </p>
              
              <div class="space-y-4 pt-2 text-sm text-neutral-700">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="font-semibold block text-neutral-900">Phone Number</span>
                    <a :href="b?.phone ? `tel:${b.phone}` : '#contact'" class="text-(--brand) hover:underline font-medium">
                      {{ b?.phone || '+92 309 9073663' }}
                    </a>
                  </div>
                </div>
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="font-semibold block text-neutral-900">Area</span>
                    <span>Block 13 Gulistan-e-Johar, Karachi</span>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b?.address || 'Oracare Dental Karachi')}`"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-md transition-all"
                >
                  <UIcon name="i-lucide-navigation" class="size-5 mr-2" />
                  Get Directions on Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden shadow-lg border border-neutral-200 aspect-[16/10] bg-neutral-100">
                <iframe
                  title="Oracare Dental Location Map"
                  src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3618.66539127815!2d67.1291596!3d24.910296!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3eb33947a90baa05%3A0xfd101b2f1ba2a350!2sOracare%20Dental!5e0!3m2!1sen!2s!4v1700000000000!5m2!1sen!2s"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 md:py-28 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16 space-y-4">
            <span class="text-sm font-semibold tracking-wider text-(--brand) uppercase">Got Questions?</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Frequently Asked Questions
            </h2>
            <p class="text-neutral-600 text-base sm:text-lg">
              Find quick answers about our clinic, operating hours, and dental treatments.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, idx) in faqs" 
              :key="idx"
              class="group bg-white rounded-2xl border border-neutral-200 p-6 shadow-xs open:shadow-md transition-all"
            >
              <summary class="flex items-center justify-between cursor-pointer font-bold text-neutral-900 text-lg list-none">
                <span>{{ faq.question }}</span>
                <span class="size-8 rounded-full bg-neutral-100 flex items-center justify-center text-neutral-600 group-open:rotate-180 transition-transform shrink-0 ml-4">
                  <UIcon name="i-lucide-chevron-down" class="size-4" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-base leading-relaxed">
                {{ faq.answer }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-20 md:py-28 bg-white border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-sm font-semibold tracking-wider text-(--brand) uppercase">Get in Touch</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Contact Oracare Dental
              </h2>
              <p class="text-neutral-600 text-base leading-relaxed">
                Reach out to us via phone or send an enquiry using our contact form. We look forward to taking care of your smile.
              </p>

              <div class="space-y-4 pt-4 text-sm text-neutral-700">
                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="font-semibold block text-neutral-900">Phone</span>
                    <a :href="b?.phone ? `tel:${b.phone}` : '#contact'" class="text-(--brand) hover:underline font-medium">
                      {{ b?.phone || '+92 309 9073663' }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="font-semibold block text-neutral-900">Location</span>
                    <span>{{ b?.address || 'shop no -3, Oracare Dental, Apartments, Faraz View, Block 13 Gulistan-e-Johar, Karachi, 75290, Pakistan' }}</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-neutral-50 p-8 sm:p-10 rounded-3xl border border-neutral-200">
              <h3 class="text-xl font-bold text-neutral-900 mb-2">Send Us a Message</h3>
              <p class="text-sm text-neutral-600 mb-6">Fill out the form below and it will open your email application with your message ready to send.</p>

              <form @submit.prevent="handleContactSubmit" class="space-y-4">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-input">Website</label>
                  <input type="text" id="website-input" v-model="honeypot" tabindex="-1" autocomplete="off" />
                </div>

                <div>
                  <label for="name" class="block text-sm font-semibold text-neutral-900 mb-1">Your Name <span class="text-red-500">*</span></label>
                  <input 
                    type="text" 
                    id="name" 
                    v-model="contactName" 
                    required 
                    maxlength="100"
                    autocomplete="name"
                    placeholder="Enter your full name"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                  />
                </div>

                <div>
                  <label for="email" class="block text-sm font-semibold text-neutral-900 mb-1">Email Address <span class="text-red-500">*</span></label>
                  <input 
                    type="email" 
                    id="email" 
                    v-model="contactEmail" 
                    required 
                    maxlength="254"
                    autocomplete="email"
                    placeholder="Enter your email address"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                  />
                </div>

                <div>
                  <label for="phone" class="block text-sm font-semibold text-neutral-900 mb-1">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="contactPhone" 
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="Enter your phone number"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                  />
                </div>

                <div>
                  <label for="message" class="block text-sm font-semibold text-neutral-900 mb-1">Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="contactMessage" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="How can we help you with your dental care?"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                  ></textarea>
                </div>

                <div class="pt-2">
                  <button 
                    type="submit"
                    class="w-full h-12 flex items-center justify-center px-6 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-md transition-all cursor-pointer"
                  >
                    <span>Send Message via Email App</span>
                    <UIcon name="i-lucide-send" class="size-4 ml-2" />
                  </button>
                </div>

                <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-sm">
                  Your email app should have opened with your message. If it did not, please contact us directly at <a :href="b?.phone ? `tel:${b.phone}` : '#contact'" class="underline font-semibold">{{ b?.phone || '+92 309 9073663' }}</a>.
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-white py-16 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
          <div class="space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-10 rounded-xl bg-(--brand) text-white flex items-center justify-center font-bold text-xl">
                O
              </div>
              <span class="font-bold text-lg tracking-tight">{{ b?.title || 'Oracare Dental' }}</span>
            </div>
            <p class="text-sm text-neutral-400 leading-relaxed">
              Professional dental clinic providing root canals, crowns, extractions, and smile makeovers in Gulistan-e-Johar, Karachi.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="font-bold text-base text-white">Quick Links</h4>
            <ul class="space-y-2 text-sm text-neutral-400">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="font-bold text-base text-white">Contact</h4>
            <ul class="space-y-2 text-sm text-neutral-400">
              <li><a :href="b?.phone ? `tel:${b.phone}` : '#contact'" class="hover:text-white transition-colors">{{ b?.phone || '+92 309 9073663' }}</a></li>
              <li><span>{{ b?.complete_address?.borough || 'Gulistan-e-Johar, Karachi' }}</span></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="font-bold text-base text-white">Hours</h4>
            <p class="text-sm text-neutral-400 leading-relaxed">
              Mon-Thu: 4–10:30 PM<br />
              Fri: 5–10:30 PM<br />
              Sat: 4–10:30 PM<br />
              Sun: Closed
            </p>
          </div>
        </div>

        <div class="pt-8 border-t border-neutral-800 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'Oracare Dental' }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a href="#location" class="hover:text-neutral-400">Location</a>
            <a href="#contact" class="hover:text-neutral-400">Contact</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-neutral-200 p-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3">
      <a 
        :href="b?.phone ? `tel:${b.phone}` : '#contact'"
        class="flex-1 inline-flex items-center justify-center py-3 px-4 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs"
      >
        <UIcon name="i-lucide-phone" class="size-4 mr-2" />
        Call Clinic
      </a>
      <a 
        href="#contact"
        class="flex-1 inline-flex items-center justify-center py-3 px-4 rounded-xl text-sm font-semibold text-neutral-700 bg-neutral-100 hover:bg-neutral-200"
      >
        <UIcon name="i-lucide-mail" class="size-4 mr-2" />
        Enquire
      </a>
    </div>
  </div>
</template>
