<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const fallbackData = {
  "longitude": 67.17017,
  "input_id": "aec22ddc-3765-433b-b157-ca95f5c22e71",
  "link": "https://www.google.com/maps/place/Dental+Clinic+Korangi+6/data=!4m7!3m6!1s0x3eb33b00006e9361:0xa306de42f93fbd2a!8m2!3d24.8289599!4d67.17017!16s%2Fg%2F11y31jbwm6!19sChIJYZNuAAA7sz4RKr0_-ULeBqM?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "11747321057273429290",
  "title": "Dental Clinic Korangi 6",
  "categories": ["Dental clinic"],
  "category": "Dental clinic",
  "address": "Area 5/D, Dental Clinic Korangi 6, Shop no 3, House no 10, Sector 86 Landhi 6 Chorangi, Sector 36 E Landhi Town, Karachi, 74900, Pakistan",
  "open_hours": {
    "Friday": ["Closed"],
    "Monday": ["6–10\u202fPM"],
    "Saturday": ["6–10\u202fPM"],
    "Sunday": ["6–10\u202fPM"],
    "Thursday": ["6–10\u202fPM"],
    "Tuesday": ["6–10\u202fPM"],
    "Wednesday": ["6–10\u202fPM"]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 316 8063245",
  "plus_code": "R5HC+H3 Landhi Town, Karachi, Pakistan",
  "review_count": 2,
  "review_rating": 3.5,
  "reviews_per_rating": { "1": 0, "2": 1, "3": 0, "4": 0, "5": 1 },
  "latitude": 24.828959899999997,
  "longtitude": 67.17017,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLe7H9ScAIjh-GxL1A8YQK5t_qPWglnALtXDKY6QRc5IyfO1bOuNao-rmagfa2j1WFAHHDilJH8tGhxYBQmbBpu1oCh-Lsc_mLLtcGZONEbsBFKwHfi4XtTikkyR2pILv6linzLiqGrjzxKZ=w408-h307-k-no",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x3eb33b00006e9361:0xa306de42f93fbd2a",
  "street_view_url": "",
  "place_id": "ChIJYZNuAAA7sz4RKr0_",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": { "link": "", "source": "" },
  "owner": { "id": "", "name": "Dental Clinic Korangi 6 (Owner)", "link": "" },
  "complete_address": {
    "borough": "Sector 36 E Landhi Town",
    "street": "Area 5/D, Shop no 3, House no 10, Sector 86 Landhi 6 Chorangi",
    "city": "Karachi",
    "postal_code": "74900",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": null,
  "user_reviews": [
    {
      "Name": "Yasir Amir",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjXDVvC5ZmmPMkJ5q6L_QSd9E1Xd4wjtDw7Cp00bsU7QCbSG3cgJ=s120-c-rp-mo-ba12-br100",
      "Rating": 2,
      "Description": "Patients bohot ziada hotey hain jaldi jana sahi hai.\nOverall good service.",
      "Images": null,
      "When": "2 years ago",
      "review_id": "ChdDSUhNMG9nS0VJQ0FnSUNkbVBQemh3RRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 2,
      "author_url": "https://www.google.com/maps/contrib/117867411752682358828/reviews?hl=en-US",
      "language": "hi",
      "translated_lang": "en",
      "text_original": "Patients bohot ziada hotey hain jaldi jana sahi hai.\nOverall good service.",
      "text_translated": "There are too many patients, it is best to leave quickly.\nOverall good service.",
      "published_at": "2024-02-11T09:13:38.099426Z"
    },
    {
      "Name": "waseem khan 8090",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjVvWJlunycaAsEBrwOXWXghl1q9KPEzG3NRwbOLQLrn20V8o4VZ7g=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "",
      "Images": null,
      "When": "5 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2pOZlduWmlNSGc1TUU1SGRXYzJjekUyZG5oU05GRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/102561823056408586450/reviews?hl=en-US",
      "language": "",
      "translated_lang": "",
      "text_original": "",
      "text_translated": "",
      "published_at": "2026-06-22T13:01:24.45935Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

const b = computed(() => rawData.value || fallbackData)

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

const pageTitle = computed(() => {
  const name = b.value?.title || 'Dental Clinic'
  const cat = b.value?.category || 'Dental Clinic'
  const city = b.value?.complete_address?.city || 'Karachi'
  return `${name} | ${cat} in ${city}`
})

const pageDescription = computed(() => {
  return `${b.value?.title || 'Dental Clinic'} offers professional dental care services in ${b.value?.complete_address?.city || 'Karachi'}. Contact us at ${b.value?.phone || ''} for consultations and appointments.`
})

useSeoMeta({
  title: pageTitle,
  description: pageDescription,
  ogTitle: pageTitle,
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDescription
})

useSchemaOrg([
  defineLocalBusiness({
    '@type': 'Dentist',
    name: b.value?.title,
    image: b.value?.thumbnail,
    telephone: b.value?.phone,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, hours]) => ({
      '@type': 'OpeningHoursSpecification',
      dayOfWeek: day,
      opens: Array.isArray(hours) && hours[0] !== 'Closed' ? '18:00' : undefined,
      closes: Array.isArray(hours) && hours[0] !== 'Closed' ? '22:00' : undefined
    })).filter(h => h.opens),
    aggregateRating: b.value?.review_count ? {
      '@type': 'AggregateRating',
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    } : undefined
  }),
  defineWebPage({
    name: pageTitle
  }),
  defineWebSite({
    name: b.value?.title
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const mobileMenuOpen = ref(false)
const activeDay = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  activeDay.value = days[new Date().getDay()]
})

const faqs = [
  {
    question: "What are your operating hours?",
    answer: "We are open Monday through Sunday from 6:00 PM to 10:00 PM. Please note that Friday hours may vary."
  },
  {
    question: "Where is the clinic located?",
    answer: `Our clinic is located at ${b.value?.complete_address?.street || b.value?.address}, ${b.value?.complete_address?.city || 'Karachi'}.`
  },
  {
    question: "How can I contact the clinic to book an appointment?",
    answer: `You can reach us directly by phone at ${b.value?.phone} or use the contact form on this page to send us a direct message.`
  },
  {
    question: "What should I expect during my visit?",
    answer: "Patients often mention that our clinic can get busy during peak hours, so we recommend arriving promptly for your scheduled time."
  }
]

useSchemaOrg([
  {
    '@type': 'FAQPage',
    mainEntity: faqs.map(f => ({
      '@type': 'Question',
      name: f.question,
      acceptedAnswer: {
        '@type': 'Answer',
        text: f.answer
      }
    }))
  }
])

const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleContactSubmit() {
  if (form.value.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    formMessage.value = `Your email app should have opened. If it did not, contact us directly at ${b.value?.phone || 'our phone number'}.`
    return
  }

  const name = form.value.name.trim()
  const email = form.value.email.trim()
  const message = form.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formMessage.value = 'Please provide a valid email address.'
    return
  }

  formStatus.value = 'sending'

  const recipient = b.value?.emails?.[0] || 'info@dentalclinic.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${form.value.phone.trim()}\n\nMessage:\n${message}`)

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formMessage.value = `Your email app should have opened. If it did not, contact us directly at ${b.value?.phone || recipient}.`
  } catch (e) {
    formStatus.value = 'error'
    formMessage.value = `Could not open email application. Please contact us directly at ${b.value?.phone || recipient}.`
  }
}
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 selection:bg-cyan-100 selection:text-cyan-900 [--brand:#0284c7] [--brand-dark:#0369a1] [--brand-soft:#f0f9ff] [--brand-ink:#0369a1] relative">
    
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-neutral-900 shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-bold text-xl tracking-tight text-neutral-900 flex items-center gap-2">
          <UIcon name="i-lucide-activity" class="size-6 text-(--brand)" />
          <span>{{ b?.title || 'Dental Clinic' }}</span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#highlights" class="hover:text-(--brand) transition-colors">Highlights</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-neutral-900 bg-neutral-100 px-4 py-2.5 rounded-full hover:bg-neutral-200 transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center font-medium px-5 py-2.5 rounded-full bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-xs">
            Contact Us
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2 text-neutral-700 hover:text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-lg"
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
        class="md:hidden absolute top-full left-0 w-full bg-white border-b border-neutral-100 shadow-lg py-6 px-6 flex flex-col gap-4"
      >
        <a href="#about" @click="mobileMenuOpen = false" class="text-base font-medium text-neutral-700 hover:text-(--brand)">About</a>
        <a href="#highlights" @click="mobileMenuOpen = false" class="text-base font-medium text-neutral-700 hover:text-(--brand)">Highlights</a>
        <a href="#reviews" @click="mobileMenuOpen = false" class="text-base font-medium text-neutral-700 hover:text-(--brand)">Reviews</a>
        <a href="#hours" @click="mobileMenuOpen = false" class="text-base font-medium text-neutral-700 hover:text-(--brand)">Hours</a>
        <a href="#location" @click="mobileMenuOpen = false" class="text-base font-medium text-neutral-700 hover:text-(--brand)">Location</a>
        <a href="#faq" @click="mobileMenuOpen = false" class="text-base font-medium text-neutral-700 hover:text-(--brand)">FAQ</a>
        <div class="pt-4 border-t border-neutral-100 flex flex-col gap-3">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center justify-center gap-2 font-medium bg-neutral-100 py-3 rounded-xl text-neutral-900">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <a href="#contact" @click="mobileMenuOpen = false" class="flex items-center justify-center font-medium bg-(--brand) text-white py-3 rounded-xl hover:bg-(--brand-dark)">
            Contact Us
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative py-20 lg:py-32 overflow-hidden bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-7 flex flex-col items-start gap-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white border border-cyan-100 text-(--brand-ink) text-xs font-semibold shadow-xs">
                <UIcon name="i-lucide-shield-check" class="size-3.5" />
                <span>{{ b?.category || 'Professional Dental Care' }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-neutral-900 text-balance">
                {{ b?.title || 'Dental Clinic Korangi 6' }}
              </h1>

              <p class="text-lg text-neutral-600 text-pretty max-w-xl">
                Providing reliable dental care services in {{ b?.complete_address?.city || 'Karachi' }}. Dedicated to maintaining your oral health and comfortable visits.
              </p>

              <div v-if="b?.review_count && b.review_count > 0" class="flex items-center gap-3 bg-white px-4 py-2 rounded-xl shadow-xs border border-neutral-100">
                <div class="flex items-center text-amber-500">
                  <UIcon name="i-lucide-star" class="size-5 fill-amber-500" />
                </div>
                <div class="text-sm">
                  <span class="font-bold text-neutral-900">{{ b.review_rating }}</span>
                  <span class="text-neutral-500 ml-1">({{ b.review_count }} verified reviews)</span>
                </div>
              </div>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact" class="px-7 py-3.5 rounded-xl bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-colors shadow-sm">
                  Get in Touch
                </a>
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="px-7 py-3.5 rounded-xl bg-white border border-neutral-200 text-neutral-800 font-medium hover:bg-neutral-50 transition-colors inline-flex items-center gap-2 shadow-xs">
                  <UIcon name="i-lucide-phone-call" class="size-4 text-(--brand)" />
                  <span>Call Now</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-xl border border-neutral-200 bg-white aspect-4/3">
                <img 
                  v-if="b?.thumbnail" 
                  :src="b.thumbnail" 
                  :alt="b?.title || 'Clinic thumbnail'" 
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 bg-neutral-100 text-neutral-400">
                  <UIcon name="i-lucide-building-2" class="size-16 mb-2 text-neutral-300" />
                  <span class="text-sm font-medium">Professional Dental Practice</span>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section id="highlights" class="py-16 bg-white border-b border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
            
            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100 flex flex-col gap-2">
              <div class="size-10 rounded-xl bg-cyan-100 text-(--brand) flex items-center justify-center mb-1">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <span class="text-xs font-semibold text-neutral-400 uppercase tracking-wider">Location</span>
              <span class="text-neutral-900 font-medium text-sm line-clamp-2">
                {{ b?.complete_address?.city || 'Karachi' }}, {{ b?.complete_address?.country || 'Pakistan' }}
              </span>
            </div>

            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100 flex flex-col gap-2">
              <div class="size-10 rounded-xl bg-cyan-100 text-(--brand) flex items-center justify-center mb-1">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <span class="text-xs font-semibold text-neutral-400 uppercase tracking-wider">Hours</span>
              <span class="text-neutral-900 font-medium text-sm">
                Mon - Sun: 6:00 PM – 10:00 PM
              </span>
            </div>

            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100 flex flex-col gap-2">
              <div class="size-10 rounded-xl bg-cyan-100 text-(--brand) flex items-center justify-center mb-1">
                <UIcon name="i-lucide-phone" class="size-5" />
              </div>
              <span class="text-xs font-semibold text-neutral-400 uppercase tracking-wider">Direct Phone</span>
              <span class="text-neutral-900 font-medium text-sm">
                {{ b?.phone || 'Available on request' }}
              </span>
            </div>

            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100 flex flex-col gap-2">
              <div class="size-10 rounded-xl bg-cyan-100 text-(--brand) flex items-center justify-center mb-1">
                <UIcon name="i-lucide-star" class="size-5" />
              </div>
              <span class="text-xs font-semibold text-neutral-400 uppercase tracking-wider">Patient Rating</span>
              <span class="text-neutral-900 font-medium text-sm">
                {{ b?.review_rating ? `${b.review_rating} / 5.0 (${b.review_count} reviews)` : 'Rated by patients' }}
              </span>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 flex flex-col gap-6">
              <div class="inline-flex items-center gap-2 text-(--brand) text-sm font-semibold tracking-wide uppercase">
                About Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Committed to your dental health and hygiene in Landhi Town
              </h2>
              <p class="text-neutral-600 text-base leading-relaxed">
                Located conveniently at Sector 86 Landhi 6 Chorangi in Karachi, {{ b?.title || 'Dental Clinic Korangi 6' }} provides essential dental services to local residents. We maintain patient care standards with professional attention during our evening operating hours.
              </p>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-neutral-700">Evening hours for convenience</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-neutral-700">Accessible location in Karachi</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-neutral-50 p-8 rounded-3xl border border-neutral-200 flex flex-col gap-6">
                <h3 class="text-xl font-bold text-neutral-900">Quick Practice Overview</h3>
                <div class="space-y-4 text-sm text-neutral-600">
                  <div class="flex justify-between py-3 border-b border-neutral-200">
                    <span class="font-medium text-neutral-900">Primary Category</span>
                    <span>{{ b?.category || 'Dental clinic' }}</span>
                  </div>
                  <div class="flex justify-between py-3 border-b border-neutral-200">
                    <span class="font-medium text-neutral-900">Neighborhood</span>
                    <span>{{ b?.complete_address?.borough || 'Landhi Town' }}</span>
                  </div>
                  <div class="flex justify-between py-3 border-b border-neutral-200">
                    <span class="font-medium text-neutral-900">City / Postal Code</span>
                    <span>{{ b?.complete_address?.city || 'Karachi' }} {{ b?.complete_address?.postal_code || '74900' }}</span>
                  </div>
                  <div class="flex justify-between py-3">
                    <span class="font-medium text-neutral-900">Contact Number</span>
                    <span>{{ b?.phone || 'Not provided' }}</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Selected Reviews Section -->
      <section id="reviews" class="py-24 bg-neutral-50 border-y border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="flex flex-col items-center text-center max-w-2xl mx-auto mb-16 gap-4">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Selected patient reviews
            </h2>
            <p class="text-neutral-600 text-base">
              Feedback from patients who have visited our clinic.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div 
              v-for="(review, index) in (b?.user_reviews || [])" 
              :key="review.review_id || index"
              class="bg-white p-8 rounded-3xl border border-neutral-200 shadow-xs flex flex-col justify-between gap-6"
            >
              <div class="flex flex-col gap-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="review.ProfilePicture" 
                      :src="review.ProfilePicture" 
                      :alt="review.Name || 'Reviewer'" 
                      class="size-10 rounded-full object-cover"
                      referrerpolicy="no-referrer"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                    <div v-else class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center text-sm">
                      {{ (review.Name || 'P').charAt(0).toUpperCase() }}
                    </div>
                    <div>
                      <h3 class="font-bold text-neutral-900 text-sm">{{ review.Name || 'Verified Patient' }}</h3>
                      <span class="text-xs text-neutral-500">{{ review.When || 'Recent' }}</span>
                    </div>
                  </div>
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon name="i-lucide-star" class="size-4 fill-amber-500" v-for="s in (review.Rating || 5)" :key="s" />
                  </div>
                </div>

                <p class="text-neutral-700 text-sm leading-relaxed italic">
                  "{{ review.text_translated || review.Description || review.text_original || 'Good service.' }}"
                </p>
              </div>

              <div class="pt-4 border-t border-neutral-100 flex items-center justify-between text-xs text-neutral-400">
                <span>Source: Google Reviews</span>
                <a v-if="review.author_url" :href="review.author_url" target="_blank" rel="noopener noreferrer" class="hover:text-(--brand) underline">
                  View original
                </a>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-24 bg-white">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="flex flex-col items-center text-center mb-16 gap-4">
            <div class="inline-flex items-center gap-2 text-(--brand) text-sm font-semibold tracking-wide uppercase">
              Schedule
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Opening Hours
            </h2>
            <p class="text-neutral-600 text-base">
              Visit us during our evening operational hours.
            </p>
          </div>

          <div class="bg-neutral-50 rounded-3xl border border-neutral-200 p-8 shadow-xs">
            <div class="divide-y divide-neutral-200">
              <div 
                v-for="(hours, day) in (b?.open_hours || {})" 
                :key="day"
                class="py-4 flex items-center justify-between first:pt-0 last:pb-0"
                :class="{ 'font-bold text-(--brand-ink)': activeDay === day }"
              >
                <div class="flex items-center gap-2">
                  <span>{{ day }}</span>
                  <span v-if="activeDay === day" class="text-xs bg-cyan-100 text-(--brand-ink) px-2 py-0.5 rounded-full font-medium">Today</span>
                </div>
                <span class="text-neutral-600">
                  {{ Array.isArray(hours) ? hours.join(', ') : hours }}
                </span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 flex flex-col gap-6">
              <div class="inline-flex items-center gap-2 text-(--brand) text-sm font-semibold tracking-wide uppercase">
                Find Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Clinic Location & Directions
              </h2>
              <p class="text-neutral-600 text-base leading-relaxed">
                {{ b?.address || 'Area 5/D, Dental Clinic Korangi 6, Karachi, Pakistan' }}
              </p>

              <div class="flex flex-col gap-4 pt-2">
                <a 
                  v-if="b?.link" 
                  :href="b.link" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-colors shadow-sm"
                >
                  <UIcon name="i-lucide-map" class="size-5" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden border border-neutral-200 shadow-md h-96 bg-neutral-200">
                <iframe
                  v-if="b?.latitude && (b?.longitude || b?.longtitude)"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude || b.longtitude}&z=15&output=embed`"
                  title="Clinic Location Map"
                ></iframe>
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 bg-neutral-100 text-neutral-500">
                  <UIcon name="i-lucide-map-pin" class="size-12 mb-2 text-neutral-400" />
                  <span class="text-sm font-medium">Karachi, Pakistan</span>
                </div>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-24 bg-white">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="flex flex-col items-center text-center mb-16 gap-4">
            <div class="inline-flex items-center gap-2 text-(--brand) text-sm font-semibold tracking-wide uppercase">
              Questions & Answers
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Frequently Asked Questions
            </h2>
            <p class="text-neutral-600 text-base">
              Find reliable answers about our clinic hours, location, and services.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, index) in faqs" 
              :key="index"
              class="group bg-neutral-50 rounded-2xl border border-neutral-200 p-6 open:bg-white open:shadow-sm transition-all"
            >
              <summary class="font-bold text-neutral-900 cursor-pointer list-none flex items-center justify-between">
                <span>{{ faq.question }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                {{ faq.answer }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <div class="lg:col-span-5 flex flex-col gap-6">
              <div class="inline-flex items-center gap-2 text-(--brand) text-sm font-semibold tracking-wide uppercase">
                Get in Touch
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Contact the Clinic
              </h2>
              <p class="text-neutral-600 text-base leading-relaxed">
                Have questions or want to inquire about visiting? Reach out to us via phone or send a message using our contact form.
              </p>

              <div class="flex flex-col gap-4 pt-4">
                <div v-if="b?.phone" class="flex items-center gap-4 p-4 bg-white rounded-2xl border border-neutral-200">
                  <div class="size-10 rounded-xl bg-cyan-100 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-neutral-400 font-semibold block">Phone</span>
                    <a :href="`tel:${b.phone}`" class="text-neutral-900 font-medium hover:text-(--brand)">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4 p-4 bg-white rounded-2xl border border-neutral-200">
                  <div class="size-10 rounded-xl bg-cyan-100 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-neutral-400 font-semibold block">Address</span>
                    <span class="text-neutral-900 font-medium text-sm">{{ b?.complete_address?.city || 'Karachi' }}, Pakistan</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-3xl border border-neutral-200 shadow-sm">
                <form @submit.prevent="handleContactSubmit" class="flex flex-col gap-6">
                  
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="flex flex-col gap-2">
                      <label for="name" class="text-sm font-semibold text-neutral-900">Your Name <span class="text-red-500">*</span></label>
                      <input 
                        type="text" 
                        id="name" 
                        v-model="form.name" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        class="px-4 py-3 rounded-xl border border-neutral-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm bg-neutral-50"
                        placeholder="John Doe"
                      />
                    </div>

                    <div class="flex flex-col gap-2">
                      <label for="email" class="text-sm font-semibold text-neutral-900">Email Address <span class="text-red-500">*</span></label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="form.email" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        class="px-4 py-3 rounded-xl border border-neutral-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm bg-neutral-50"
                        placeholder="john@example.com"
                      />
                    </div>
                  </div>

                  <div class="flex flex-col gap-2">
                    <label for="phone" class="text-sm font-semibold text-neutral-900">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="phone" 
                      v-model="form.phone" 
                      maxlength="30"
                      autocomplete="tel"
                      class="px-4 py-3 rounded-xl border border-neutral-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm bg-neutral-50"
                      placeholder="+92 ..."
                    />
                  </div>

                  <div class="flex flex-col gap-2">
                    <label for="message" class="text-sm font-semibold text-neutral-900">Message <span class="text-red-500">*</span></label>
                    <textarea 
                      id="message" 
                      v-model="form.message" 
                      required 
                      maxlength="2000"
                      rows="4"
                      class="px-4 py-3 rounded-xl border border-neutral-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm bg-neutral-50"
                      placeholder="How can we help you?"
                    ></textarea>
                  </div>

                  <div class="flex flex-col gap-4">
                    <button 
                      type="submit" 
                      :disabled="formStatus === 'sending'"
                      class="w-full py-4 rounded-xl bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-colors shadow-sm disabled:opacity-50 min-h-[44px]"
                    >
                      Send Message
                    </button>

                    <p class="text-xs text-neutral-500 text-center">
                      This form opens your email app with your message ready to send.
                    </p>

                    <div v-if="formMessage" aria-live="polite" class="p-4 rounded-xl text-sm font-medium" :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-red-50 text-red-800 border border-red-200'">
                      {{ formMessage }}
                    </div>
                  </div>

                </form>
              </div>
            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-neutral-200 py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center justify-between gap-6">
        <div class="flex items-center gap-2">
          <UIcon name="i-lucide-activity" class="size-5 text-(--brand)" />
          <span class="font-bold text-neutral-900">{{ b?.title || 'Dental Clinic' }}</span>
        </div>

        <div class="text-xs text-neutral-500 text-center md:text-right">
          &copy; {{ new Date().getFullYear() }} {{ b?.title || 'Dental Clinic' }}. All rights reserved.
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 p-4 pb-[env(safe-area-inset-bottom)] flex items-center gap-3">
      <a 
        v-if="b?.phone" 
        :href="`tel:${b.phone}`" 
        class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-neutral-100 text-neutral-900 font-semibold text-sm shadow-xs"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm shadow-sm"
      >
        <UIcon name="i-lucide-mail" class="size-4" />
        <span>Contact</span>
      </a>
    </div>

  </div>
</template>
