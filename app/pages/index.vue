<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  title: "Faisal Dental Clinic",
  categories: ["Dental clinic"],
  category: "Dental clinic",
  address: "2 Rahat Commercial Lane 2, D.H.A Phase 6 Rahat Commercial Area Phase 6 Defence Housing Authority, Karachi, 75500, Pakistan",
  open_hours: {
    Friday: ["9 AM–1 PM", "5–9 PM"],
    Monday: ["9 AM–1 PM", "5–9 PM"],
    Saturday: ["9 AM–1 PM", "5–9 PM"],
    Sunday: ["Closed"],
    Thursday: ["9 AM–1 PM", "5–9 PM"],
    Tuesday: ["9 AM–1 PM", "5–9 PM"],
    Wednesday: ["9 AM–1 PM", "5–9 PM"]
  },
  phone: "+92 322 3688459",
  review_count: 2,
  review_rating: 5,
  latitude: 24.8092418,
  longitude: 67.06976279999999,
  timezone: "Asia/Karachi",
  complete_address: {
    borough: "D.H.A Phase 6 Rahat Commercial Area",
    street: "2 Rahat Commercial Lane 2",
    city: "Karachi",
    postal_code: "75500",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "Syed Hassan Abbas",
      Rating: 5,
      Description: "Very humble n good doctor. been visiting him since 2002",
      published_at: "2019-01-15T12:15:21Z"
    }
  ]
})

const businessName = computed(() => b.value?.title || 'Faisal Dental Clinic')
const businessCategory = computed(() => b.value?.category || 'Dental Clinic')
const businessCity = computed(() => b.value?.complete_address?.city || 'Karachi')

useSeoMeta({
  title: `${businessName.value} | ${businessCategory.value} in ${businessCity.value}`,
  description: `Professional dental care services at ${businessName.value} located in ${b.value?.complete_address?.borough || businessCity.value}. Expert treatments, patient care, and trusted local dentistry.`,
  ogTitle: `${businessName.value} | ${businessCategory.value}`,
  ogDescription: `Professional dental care services at ${businessName.value} in ${businessCity.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessName.value}`,
  twitterDescription: `Professional dental care services at ${businessName.value} in ${businessCity.value}.`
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const mobileMenuOpen = ref(false)
const activeDay = ref('')

const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

onMounted(() => {
  try {
    const tz = b.value?.timezone || 'UTC'
    const todayStr = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz }).format(new Date())
    activeDay.value = todayStr
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    activeDay.value = days[new Date().getDay()]
  }
})

// Contact form state
const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // honeypot
const formStatus = ref<'idle' | 'success'>('idle')
const formError = ref('')

function handleContactSubmit() {
  formError.value = ''
  if (formWebsite.value) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  const name = formName.value.trim()
  const email = formEmail.value.trim()
  const message = formMessage.value.trim()

  if (!name || !email || !message) {
    formError.value = 'Please fill in all required fields.'
    return
  }

  if (name.length > 100 || email.length > 254 || message.length > 2000) {
    formError.value = 'Input exceeds allowed length limits.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formError.value = 'Please enter a valid email address.'
    return
  }

  const recipient = 'info@faisaldentalclinic.example' // fallback if no explicit email provided
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${formPhone.value.trim() || 'Not provided'}\n\nMessage:\n${message}`)

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

const mapQuery = computed(() => {
  const lat = b.value?.latitude
  const lon = b.value?.longitude || b.value?.longtitude
  if (lat && lon) {
    return `${lat},${lon}`
  }
  return encodeURIComponent(b.value?.address || 'Karachi, Pakistan')
})

const mapEmbedUrl = computed(() => {
  return `https://maps.google.com/maps?q=${mapQuery.value}&t=&z=15&ie=UTF8&iwloc=&output=embed`
})

const mapExternalUrl = computed(() => {
  if (b.value?.link) return b.value.link
  const lat = b.value?.latitude
  const lon = b.value?.longitude || b.value?.longtitude
  if (lat && lon) {
    return `https://www.google.com/maps/search/?api=1&query=${lat},${lon}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value?.address || '')}`
})

const cleanedReviews = computed(() => {
  const reviews = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return reviews.filter(r => {
    const text = r?.text_original || r?.Description || r?.text_translated
    return typeof text === 'string' && text.trim().length > 0
  }).slice(0, 6)
})
</script>

<template>
  <div class="min-h-screen bg-white text-neutral-900 font-sans antialiased selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-neutral-900">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 text-neutral-900 font-semibold text-lg tracking-tight">
          <UIcon name="i-lucide-activity" class="size-6 text-(--brand)" />
          <span>{{ businessName }}</span>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-neutral-900 transition-colors">About</a>
          <a href="#services" class="hover:text-neutral-900 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-neutral-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-neutral-900 transition-colors">Hours</a>
          <a href="#location" class="hover:text-neutral-900 transition-colors">Location</a>
          <a href="#faq" class="hover:text-neutral-900 transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <template v-if="b?.phone">
            <a :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-neutral-900 bg-neutral-100 hover:bg-neutral-200 px-4 py-2.5 rounded-full transition-colors">
              <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
              <span>{{ b.phone }}</span>
            </a>
          </template>
          <a href="#contact" class="inline-flex items-center justify-center text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-5 py-2.5 rounded-full transition-colors shadow-xs">
            Contact Us
          </a>
        </div>

        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 text-neutral-700 hover:text-neutral-900 rounded-lg focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-neutral-100 px-4 pt-2 pb-6 space-y-3">
        <a @click="mobileMenuOpen = false" href="#about" class="block py-2 text-neutral-600 font-medium hover:text-neutral-900">About</a>
        <a @click="mobileMenuOpen = false" href="#services" class="block py-2 text-neutral-600 font-medium hover:text-neutral-900">Services</a>
        <a @click="mobileMenuOpen = false" href="#reviews" class="block py-2 text-neutral-600 font-medium hover:text-neutral-900">Reviews</a>
        <a @click="mobileMenuOpen = false" href="#hours" class="block py-2 text-neutral-600 font-medium hover:text-neutral-900">Hours</a>
        <a @click="mobileMenuOpen = false" href="#location" class="block py-2 text-neutral-600 font-medium hover:text-neutral-900">Location</a>
        <a @click="mobileMenuOpen = false" href="#faq" class="block py-2 text-neutral-600 font-medium hover:text-neutral-900">FAQ</a>
        <div class="pt-2 flex flex-col gap-2">
          <template v-if="b?.phone">
            <a :href="`tel:${b.phone}`" class="flex items-center justify-center gap-2 text-sm font-semibold text-neutral-900 bg-neutral-100 py-3 rounded-xl">
              <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
              <span>{{ b.phone }}</span>
            </a>
          </template>
          <a @click="mobileMenuOpen = false" href="#contact" class="flex items-center justify-center text-sm font-semibold text-white bg-(--brand) py-3 rounded-xl shadow-xs">
            Contact Us
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-28 lg:pb-36 bg-gradient-to-b from-(--brand-soft)/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white border border-neutral-200 text-xs font-semibold text-neutral-700 shadow-xs">
                <UIcon name="i-lucide-award" class="size-3.5 text-(--brand)" />
                <span>{{ businessCategory }} in {{ businessCity }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-neutral-900 text-balance">
                {{ businessName }}
              </h1>

              <p class="text-lg sm:text-xl text-neutral-600 text-pretty max-w-2xl mx-auto lg:mx-0">
                Delivering professional, gentle, and reliable dental care for patients and families in {{ b?.complete_address?.borough || businessCity }}. Trusted expertise with a comfortable patient experience.
              </p>

              <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-2">
                <a href="#contact" class="inline-flex items-center justify-center font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-6 py-3.5 rounded-xl transition-colors shadow-sm">
                  Book an Appointment
                </a>
                <template v-if="b?.phone">
                  <a :href="`tel:${b.phone}`" class="inline-flex items-center justify-center font-semibold text-neutral-900 bg-white border border-neutral-300 hover:bg-neutral-50 px-6 py-3.5 rounded-xl transition-colors shadow-xs">
                    <UIcon name="i-lucide-phone" class="size-4 mr-2 text-(--brand)" />
                    Call Now
                  </a>
                </template>
              </div>

              <div class="pt-6 flex items-center justify-center lg:justify-start gap-6 border-t border-neutral-200/60">
                <div v-if="b?.review_rating" class="flex items-center gap-2">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="text-sm font-bold text-neutral-900">{{ b.review_rating }} / 5</span>
                </div>
                <div v-if="b?.review_count" class="text-sm text-neutral-600 font-medium">
                  Based on <span class="font-bold text-neutral-900">{{ b.review_count }}</span> patient reviews
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-3xl overflow-hidden shadow-xl border border-neutral-200/80 bg-neutral-900 aspect-4/3 flex items-center justify-center text-white">
                <template v-if="b?.images && b.images.length > 0">
                  <img 
                    :src="b.images[0]" 
                    :alt="businessName" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                  />
                </template>
                <template v-else>
                  <div class="absolute inset-0 bg-gradient-to-br from-neutral-900 to-neutral-800 flex flex-col items-center justify-center p-8 text-center">
                    <div class="size-16 rounded-2xl bg-white/10 flex items-center justify-center mb-4 text-(--brand)">
                      <UIcon name="i-lucide-stethoscope" class="size-8" />
                    </div>
                    <h3 class="text-xl font-bold mb-2">{{ businessName }}</h3>
                    <p class="text-sm text-neutral-400">Committed to your dental health and confident smile.</p>
                  </div>
                </template>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="py-12 bg-white border-b border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100 flex items-start gap-4">
              <div class="p-3 rounded-xl bg-white text-(--brand) shadow-xs">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-semibold uppercase tracking-wider text-neutral-500">Location</p>
                <p class="text-sm font-semibold text-neutral-900 mt-1">{{ b?.complete_address?.borough || businessCity }}</p>
              </div>
            </div>

            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100 flex items-start gap-4">
              <div class="p-3 rounded-xl bg-white text-(--brand) shadow-xs">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-semibold uppercase tracking-wider text-neutral-500">Status</p>
                <p class="text-sm font-semibold text-neutral-900 mt-1">Open 6 Days a Week</p>
              </div>
            </div>

            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100 flex items-start gap-4">
              <div class="p-3 rounded-xl bg-white text-(--brand) shadow-xs">
                <UIcon name="i-lucide-star" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-semibold uppercase tracking-wider text-neutral-500">Rating</p>
                <p class="text-sm font-semibold text-neutral-900 mt-1">{{ b?.review_rating || '5.0' }} / 5.0 Rating</p>
              </div>
            </div>

            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100 flex items-start gap-4">
              <div class="p-3 rounded-xl bg-white text-(--brand) shadow-xs">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-semibold uppercase tracking-wider text-neutral-500">Category</p>
                <p class="text-sm font-semibold text-neutral-900 mt-1">{{ businessCategory }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <UBadge variant="subtle" color="primary">About Our Practice</UBadge>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Dedicated dental care focused on your comfort and well-being.
              </h2>
              <p class="text-neutral-600 leading-relaxed">
                Located in the heart of {{ b?.complete_address?.borough || businessCity }}, {{ businessName }} provides professional dental treatments in a welcoming and hygienic environment. Patients frequently highlight the humble and attentive care provided here.
              </p>
              <div class="grid sm:grid-cols-2 gap-4 pt-4">
                <div class="flex items-start gap-3">
                  <div class="mt-1 size-5 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-3.5" />
                  </div>
                  <span class="text-sm font-medium text-neutral-800">Experienced professional care</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="mt-1 size-5 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-3.5" />
                  </div>
                  <span class="text-sm font-medium text-neutral-800">Convenient location in DHA</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="mt-1 size-5 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-3.5" />
                  </div>
                  <span class="text-sm font-medium text-neutral-800">Flexible consultation hours</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="mt-1 size-5 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-3.5" />
                  </div>
                  <span class="text-sm font-medium text-neutral-800">Trusted local reputation</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="p-8 sm:p-10 rounded-3xl bg-(--brand-soft) border border-sky-100 space-y-6">
                <h3 class="text-xl font-bold text-neutral-900">Practice Information</h3>
                <div class="space-y-4 text-sm text-neutral-700">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) mt-0.5 shrink-0" />
                    <span>{{ b?.address || 'Address available upon request' }}</span>
                  </div>
                  <div v-if="b?.phone" class="flex items-center gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0" />
                    <a :href="`tel:${b.phone}`" class="font-semibold text-neutral-900 hover:underline">{{ b.phone }}</a>
                  </div>
                  <div class="flex items-center gap-3">
                    <UIcon name="i-lucide-calendar" class="size-5 text-(--brand) shrink-0" />
                    <span>Open Monday through Saturday</span>
                  </div>
                </div>
                <div class="pt-4">
                  <a href="#contact" class="inline-flex items-center justify-center w-full font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) py-3 rounded-xl transition-colors shadow-xs">
                    Get in Touch
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-neutral-50 border-y border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <UBadge variant="subtle" color="primary">Our Services</UBadge>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Professional Dental Care Services
            </h2>
            <p class="text-neutral-600">
              Comprehensive dental solutions tailored to maintain your oral health and bright smile.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="p-8 rounded-3xl bg-white border border-neutral-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">General Dentistry</h3>
              <p class="text-sm text-neutral-600 leading-relaxed">
                Routine check-ups, cleanings, and preventive care to keep your teeth and gums healthy.
              </p>
            </div>

            <div class="p-8 rounded-3xl bg-white border border-neutral-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Restorative Treatments</h3>
              <p class="text-sm text-neutral-600 leading-relaxed">
                Treatments designed to restore function, structure, and aesthetics to damaged or missing teeth.
              </p>
            </div>

            <div class="p-8 rounded-3xl bg-white border border-neutral-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-shield-plus" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Patient Consultation</h3>
              <p class="text-sm text-neutral-600 leading-relaxed">
                Personalized consultations and diagnoses for all your dental health concerns and questions.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section (if images exist) -->
      <section v-if="b?.images && b.images.length > 0" id="gallery" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <UBadge variant="subtle" color="primary">Gallery</UBadge>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Clinic Gallery
            </h2>
            <p class="text-neutral-600">
              A glimpse into our clinical environment.
            </p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in b.images.slice(0, 9)" :key="idx" class="rounded-2xl overflow-hidden aspect-4/3 bg-neutral-100 border border-neutral-200">
              <img :src="img" :alt="`${businessName} image ${idx + 1}`" class="w-full h-full object-cover hover:scale-105 transition-transform duration-300" loading="lazy" referrerpolicy="no-referrer" />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-neutral-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <UBadge variant="subtle" color="primary" class="bg-sky-950 text-sky-200 border-sky-800">Why Choose Us</UBadge>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white">
                Trusted care built on consistency and patient trust.
              </h2>
              <p class="text-neutral-300 leading-relaxed">
                Patients have trusted {{ businessName }} for years due to our calm demeanor, clear explanations, and reliable dental treatments.
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4">
                  <div class="size-8 rounded-xl bg-sky-900/60 text-sky-400 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-user-check" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-white">Experienced Practitioner</h3>
                    <p class="text-sm text-neutral-400 mt-1">Long-standing patient relationships built over years of dedicated service.</p>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="size-8 rounded-xl bg-sky-900/60 text-sky-400 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-white">Accessible Location</h3>
                    <p class="text-sm text-neutral-400 mt-1">Conveniently situated at Rahat Commercial Lane 2 in DHA Phase 6, Karachi.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="p-8 sm:p-12 rounded-3xl bg-neutral-800 border border-neutral-700/80 space-y-6">
                <h3 class="text-2xl font-bold text-white">Ready for your visit?</h3>
                <p class="text-neutral-300 text-sm">
                  Contact us today to schedule your consultation or appointment. We are ready to assist you.
                </p>
                <div class="pt-2 flex flex-col sm:flex-row gap-4">
                  <a href="#contact" class="inline-flex items-center justify-center font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-6 py-3.5 rounded-xl transition-colors">
                    Send a Message
                  </a>
                  <template v-if="b?.phone">
                    <a :href="`tel:${b.phone}`" class="inline-flex items-center justify-center font-semibold text-neutral-900 bg-white hover:bg-neutral-100 px-6 py-3.5 rounded-xl transition-colors">
                      <UIcon name="i-lucide-phone" class="size-4 mr-2 text-(--brand)" />
                      {{ b.phone }}
                    </a>
                  </template>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-4">
              <UBadge variant="subtle" color="primary">Patient Testimonials</UBadge>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Selected reviews
              </h2>
              <p class="text-neutral-600">
                What patients say about their experience at {{ businessName }}.
              </p>
            </div>
            <div v-if="b?.review_rating" class="flex items-center gap-4 bg-neutral-50 border border-neutral-200 px-6 py-4 rounded-2xl">
              <div class="text-3xl font-bold text-neutral-900">{{ b.review_rating }}</div>
              <div>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <p class="text-xs text-neutral-500 mt-1">Based on {{ b.review_count || 2 }} reviews</p>
              </div>
            </div>
          </div>

          <div v-if="cleanedReviews.length > 0" class="grid md:grid-cols-2 gap-6">
            <div v-for="(review, idx) in cleanedReviews" :key="review.review_id || idx" class="p-8 rounded-3xl bg-neutral-50 border border-neutral-200/80 flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <UAvatar :src="review.ProfilePicture" :alt="review.Name || 'Patient'" size="md" />
                    <div>
                      <h3 class="font-bold text-neutral-900 text-sm">{{ review.Name || 'Verified Patient' }}</h3>
                      <p class="text-xs text-neutral-500" v-if="review.published_at">{{ new Date(review.published_at).toLocaleDateString() }}</p>
                    </div>
                  </div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-3.5 fill-current" />
                  </div>
                </div>
                <p class="text-neutral-700 text-sm leading-relaxed">
                  "{{ review.text_original || review.Description || review.text_translated }}"
                </p>
              </div>
            </div>
          </div>
          <div v-else class="text-center py-12 text-neutral-500">
            No patient reviews available to display at this moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <UBadge variant="subtle" color="primary">Schedule</UBadge>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Opening Hours
            </h2>
            <p class="text-neutral-600">
              Visit us during our regular consultation and treatment hours.
            </p>
          </div>

          <div class="bg-white rounded-3xl border border-neutral-200/80 shadow-xs overflow-hidden">
            <div class="divide-y divide-neutral-100">
              <div 
                v-for="day in daysOrder" 
                :key="day" 
                class="flex items-center justify-between px-6 py-4 sm:px-8 transition-colors"
                :class="{ 'bg-(--brand-soft)/50 font-semibold': activeDay === day }"
              >
                <div class="flex items-center gap-3">
                  <span class="text-neutral-900">{{ day }}</span>
                  <UBadge v-if="activeDay === day" size="xs" color="primary" variant="subtle">Today</UBadge>
                </div>
                <div class="text-sm font-medium text-neutral-600">
                  <template v-if="b?.open_hours?.[day]">
                    <span v-for="(timeSlot, idx) in b.open_hours[day]" :key="idx" class="block sm:inline sm:ml-2">
                      {{ timeSlot }}
                    </span>
                  </template>
                  <span v-else class="text-neutral-400">Closed</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <UBadge variant="subtle" color="primary">Location & Contact</UBadge>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Find Our Clinic
            </h2>
            <p class="text-neutral-600">
              Conveniently located in DHA Phase 6, Karachi.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-8 items-stretch">
            <div class="lg:col-span-5 p-8 sm:p-10 rounded-3xl bg-neutral-50 border border-neutral-200/80 flex flex-col justify-between space-y-6">
              <div class="space-y-6">
                <h3 class="text-xl font-bold text-neutral-900">Clinic Address</h3>
                <div class="space-y-4 text-sm text-neutral-700">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) mt-0.5 shrink-0" />
                    <span>{{ b?.address || '2 Rahat Commercial Lane 2, DHA Phase 6, Karachi' }}</span>
                  </div>
                  <div v-if="b?.phone" class="flex items-center gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0" />
                    <a :href="`tel:${b.phone}`" class="font-semibold text-neutral-900 hover:underline">{{ b.phone }}</a>
                  </div>
                </div>
              </div>
              <div class="pt-4">
                <a :href="mapExternalUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full font-semibold text-neutral-900 bg-white border border-neutral-300 hover:bg-neutral-50 py-3 rounded-xl transition-colors shadow-xs">
                  <span>Get Directions in Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="size-4 ml-2" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 rounded-3xl overflow-hidden border border-neutral-200/80 min-h-[350px] bg-neutral-100">
              <iframe 
                :src="mapEmbedUrl" 
                class="w-full h-full min-h-[350px] border-0" 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
                title="Google Maps Location"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-100">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <UBadge variant="subtle" color="primary">FAQ</UBadge>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Frequently Asked Questions
            </h2>
            <p class="text-neutral-600">
              Common questions about our clinic, hours, and appointments.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group p-6 rounded-2xl bg-white border border-neutral-200/80 shadow-xs open:bg-neutral-50 transition-colors">
              <summary class="flex items-center justify-between font-semibold text-neutral-900 cursor-pointer list-none">
                <span>What are your operating hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-neutral-600 leading-relaxed">
                We are open Monday through Saturday with split timings: 9 AM to 1 PM and 5 PM to 9 PM. We are closed on Sundays.
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-white border border-neutral-200/80 shadow-xs open:bg-neutral-50 transition-colors">
              <summary class="flex items-center justify-between font-semibold text-neutral-900 cursor-pointer list-none">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-neutral-600 leading-relaxed">
                Our clinic is located at 2 Rahat Commercial Lane 2, DHA Phase 6 Rahat Commercial Area, Defence Housing Authority, Karachi.
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-white border border-neutral-200/80 shadow-xs open:bg-neutral-50 transition-colors">
              <summary class="flex items-center justify-between font-semibold text-neutral-900 cursor-pointer list-none">
                <span>How can I schedule an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-neutral-600 leading-relaxed">
                You can easily contact us by calling our phone number directly or by submitting an enquiry through our contact form below.
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-white border border-neutral-200/80 shadow-xs open:bg-neutral-50 transition-colors">
              <summary class="flex items-center justify-between font-semibold text-neutral-900 cursor-pointer list-none">
                <span>What dental services do you offer?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-neutral-600 leading-relaxed">
                We offer general dentistry, restorative treatments, check-ups, and professional dental consultations.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white border-t border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <UBadge variant="subtle" color="primary">Get in Touch</UBadge>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Contact Us
            </h2>
            <p class="text-neutral-600">
              Reach out to us with any questions or to schedule your visit.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-12 items-start">
            <div class="lg:col-span-5 space-y-8">
              <div class="p-8 sm:p-10 rounded-3xl bg-neutral-50 border border-neutral-200/80 space-y-6">
                <h3 class="text-xl font-bold text-neutral-900">Contact Information</h3>
                
                <div class="space-y-4 text-sm text-neutral-700">
                  <div class="flex items-start gap-4">
                    <div class="p-2.5 rounded-xl bg-white text-(--brand) shadow-xs shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <p class="font-semibold text-neutral-900">Address</p>
                      <p class="mt-0.5 text-neutral-600">{{ b?.address || '2 Rahat Commercial Lane 2, DHA Phase 6, Karachi' }}</p>
                    </div>
                  </div>

                  <div v-if="b?.phone" class="flex items-start gap-4">
                    <div class="p-2.5 rounded-xl bg-white text-(--brand) shadow-xs shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <p class="font-semibold text-neutral-900">Phone</p>
                      <a :href="`tel:${b.phone}`" class="mt-0.5 text-neutral-600 hover:text-neutral-900 block font-medium">{{ b.phone }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="p-2.5 rounded-xl bg-white text-(--brand) shadow-xs shrink-0">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <p class="font-semibold text-neutral-900">Hours</p>
                      <p class="mt-0.5 text-neutral-600">Mon - Sat: 9 AM–1 PM, 5–9 PM</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="p-8 sm:p-10 rounded-3xl bg-white border border-neutral-200/80 shadow-sm">
                <form @submit.prevent="handleContactSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                  </div>

                  <div v-if="formError" class="p-4 rounded-xl bg-red-50 border border-red-200 text-sm text-red-700 font-medium" role="alert">
                    {{ formError }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-sm text-emerald-800 font-medium" role="status" aria-live="polite">
                    Your email application should have opened with your message ready. If it did not, please contact us directly by phone.
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-semibold text-neutral-900">Your Name <span class="text-red-500">*</span></label>
                      <input 
                        type="text" 
                        id="name" 
                        v-model="formName" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-neutral-900 text-sm"
                        placeholder="John Doe"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-semibold text-neutral-900">Email Address <span class="text-red-500">*</span></label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="formEmail" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-neutral-900 text-sm"
                        placeholder="john@example.com"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-semibold text-neutral-900">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="phone" 
                      v-model="formPhone" 
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-neutral-900 text-sm"
                      placeholder="+92 300 1234567"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-semibold text-neutral-900">Message <span class="text-red-500">*</span></label>
                    <textarea 
                      id="message" 
                      v-model="formMessage" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-neutral-900 text-sm"
                      placeholder="Please let us know how we can help you..."
                    ></textarea>
                  </div>

                  <div>
                    <button 
                      type="submit" 
                      class="w-full inline-flex items-center justify-center font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) py-4 px-6 rounded-xl transition-colors shadow-sm min-h-[44px]"
                    >
                      Send Message
                    </button>
                    <p class="text-xs text-neutral-500 text-center mt-3">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-white border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-12 pb-12 border-b border-neutral-800">
          <div class="md:col-span-5 space-y-4">
            <div class="flex items-center gap-2 text-white font-semibold text-lg tracking-tight">
              <UIcon name="i-lucide-activity" class="size-6 text-(--brand)" />
              <span>{{ businessName }}</span>
            </div>
            <p class="text-neutral-400 text-sm leading-relaxed max-w-md">
              Professional dental care services in {{ b?.complete_address?.borough || businessCity }}. Committed to your oral health and comfortable patient experience.
            </p>
          </div>

          <div class="md:col-span-4 space-y-4">
            <h3 class="font-semibold text-sm text-neutral-200 uppercase tracking-wider">Navigation</h3>
            <ul class="space-y-2 text-sm text-neutral-400">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="md:col-span-3 space-y-4">
            <h3 class="font-semibold text-sm text-neutral-200 uppercase tracking-wider">Contact</h3>
            <div class="space-y-3 text-sm text-neutral-400">
              <p>{{ b?.address || '2 Rahat Commercial Lane 2, DHA Phase 6, Karachi' }}</p>
              <p v-if="b?.phone">
                <a :href="`tel:${b.phone}`" class="hover:text-white transition-colors font-medium">{{ b.phone }}</a>
              </p>
            </div>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <p>{{ businessCategory }} in {{ businessCity }}</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 p-3 px-4 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <template v-if="b?.phone">
        <a :href="`tel:${b.phone}`" class="flex-1 inline-flex items-center justify-center gap-2 font-semibold text-neutral-900 bg-neutral-100 hover:bg-neutral-200 py-3 rounded-xl text-sm transition-colors">
          <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
          <span>Call</span>
        </a>
      </template>
      <a href="#contact" class="flex-1 inline-flex items-center justify-center gap-2 font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) py-3 rounded-xl text-sm transition-colors shadow-xs">
        <UIcon name="i-lucide-mail" class="size-4" />
        <span>Enquire</span>
      </a>
    </div>
  </div>
</template>
