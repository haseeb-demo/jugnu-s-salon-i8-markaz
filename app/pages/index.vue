<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single business data source fallback
const b = computed(() => live.value || {
  longitude: 73.0766367,
  input_id: "f56852cd-755a-4a92-a0e5-cb24dab882d4",
  link: "https://www.google.com/maps/place/Jugnu%27s+Salon+I8+Markaz/data=!4m7!3m6!1s0x38dfed053adb53f1:0xa0599c63f5274581!8m2!3d33.6671886!4d73.0766367!16s%2Fg%2F11d_2fhcsc!19sChIJ8VPbOgXt3zgRgUUn9WOcWaA?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  cid: "11554438272124405121",
  title: "Jugnu's Salon I8 Markaz",
  categories: ["Beauty salon"],
  category: "Beauty salon",
  address: "First Floor, Jugnu's Salon I8 Markaz, Interlace Rd, I-8 Markaz I 8 Markaz I-8, Islamabad, 44790, Pakistan",
  open_hours: {
    Friday: ["10:30 AM–8:30 PM"],
    Monday: ["10:30 AM–8:30 PM"],
    Saturday: ["10:30 AM–8:30 PM"],
    Sunday: ["10:30 AM–8:30 PM"],
    Thursday: ["10:30 AM–8:30 PM"],
    Tuesday: ["10:30 AM–8:30 PM"],
    Wednesday: ["10:30 AM–8:30 PM"]
  },
  popular_times: {},
  web_site: "",
  phone: "+92 305 5959954",
  plus_code: "M38G+VM Islamabad, Pakistan",
  review_count: 1315,
  review_rating: 4.8,
  reviews_per_rating: { "1": 53, "2": 5, "3": 14, "4": 57, "5": 1186 },
  latitude: 33.667188599999996,
  longtitude: 73.0766367,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcDj3b9zGYQCdk2I-1GyHcrMAWVkPlTi8syjbN3ldYqJrgYYTg9ZuWtSjD6ccj-8mhQTbO1OIiTrltbWprH3BLQWWS_5LnGfldpkl4ZzuqO4enyjTe3I4FLuSGSsqu6NQcHBq0DDrjji-lP=w408-h501-k-no",
  timezone: "Asia/Karachi",
  price_range: "",
  data_id: "0x38dfed053adb53f1:0xa0599c63f5274581",
  street_view_url: "",
  place_id: "ChIJ8VPbOgXt3zgRgUUn9WOcWaA",
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: "", source: "" },
  owner: { id: "109353259072913704114", name: "Jugnu's Salon I8 Markaz (Owner)", link: "https://www.google.com/maps/contrib/109353259072913704114" },
  complete_address: { borough: "I-8 Markaz I 8 Markaz I-8", street: "First Floor, Interlace Rd", city: "Islamabad", postal_code: "44790", state: "", country: "PK" },
  credit_cards_accepted: null,
  about: [{ id: "accessibility", name: "Accessibility", options: [{ name: "Wheelchair accessible restroom", enabled: true }] }],
  user_reviews: [],
  user_reviews_extended: null,
  emails: null
})

const bizTitle = computed(() => b.value?.title || 'Jugnu\'s Salon I8 Markaz')
const bizCategory = computed(() => b.value?.category || 'Beauty salon')
const bizCity = computed(() => b.value?.complete_address?.city || 'Islamabad')
const bizPhone = computed(() => b.value?.phone || '+92 305 5959954')
const bizAddress = computed(() => b.value?.address || 'First Floor, Interlace Rd, I-8 Markaz, Islamabad')
const bizRating = computed(() => b.value?.review_rating || 4.8)
const bizReviewCount = computed(() => b.value?.review_count || 1315)
const bizThumbnail = computed(() => b.value?.thumbnail || '')

useSeoMeta({
  title: `${bizTitle.value} | ${bizCategory.value} in ${bizCity.value}`,
  description: `Visit ${bizTitle.value}, a premier ${bizCategory.value} located in ${bizCity.value}. Rated ${bizRating.value} stars by over ${bizReviewCount.value} clients. Book your appointment today.`,
  ogTitle: `${bizTitle.value} | ${bizCategory.value} in ${bizCity.value}`,
  ogDescription: `Experience professional beauty and styling services at ${bizTitle.value} in ${bizCity.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${bizTitle.value} | ${bizCategory.value}`,
  twitterDescription: `Top-rated ${bizCategory.value} in ${bizCity.value}. Rated ${bizRating.value}/5 stars.`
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

// Helpers
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

// Mobile Menu State
const mobileMenuOpen = ref(false)
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

// Today's hours logic
const todayString = ref('')
onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const currentDay = days[new Date().getDay()]
    const hoursObj = b.value?.open_hours
    if (hoursObj && typeof hoursObj === 'object' && hoursObj[currentDay]) {
      const val = hoursObj[currentDay]
      todayString.value = Array.isArray(val) ? val.join(', ') : String(val)
    }
  } catch {
    todayString.value = ''
  }
})

// Contact Form State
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
  if (cleanString(form.value.website)) {
    // Honeypot triggered
    formStatus.value = 'success'
    formMessage.value = 'Thank you for your message. We will get back to you shortly.'
    return
  }

  const name = cleanString(form.value.name)
  const email = cleanString(form.value.email)
  const message = cleanString(form.value.message)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields.'
    return
  }

  // Basic email check
  if (!email.includes('@') || !email.includes('.')) {
    formStatus.value = 'error'
    formMessage.value = 'Please enter a valid email address.'
    return
  }

  formStatus.value = 'sending'

  const recipient = safeArray(b.value?.emails)[0] || 'info@salons.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${form.value.phone || 'Not provided'}\n\nMessage:\n${message}`)

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formMessage.value = `Your email app should have opened. If it did not, contact us directly at ${recipient}.`
  } catch {
    formStatus.value = 'error'
    formMessage.value = `Unable to open email app. Please email us directly at ${recipient}.`
  }
}

// Reviews computation
const reviewsList = computed(() => {
  const standard = safeArray(b.value?.user_reviews)
  const extended = safeArray(b.value?.user_reviews_extended)
  const map = new Map()
  for (const r of [...standard, ...extended]) {
    if (r && typeof r === 'object' && (r.review_id || r.Name)) {
      const id = r.review_id || r.Name
      if (!map.has(id)) {
        map.set(id, r)
      }
    }
  }
  return Array.from(map.values()).filter(r => cleanString(r.Description || r.text_original)).slice(0, 6)
})

// Enabled accessibility options
const enabledAttributes = computed(() => {
  const aboutList = safeArray(b.value?.about)
  const attrs: string[] = []
  for (const group of aboutList) {
    if (group && typeof group === 'object' && Array.isArray(group.options)) {
      for (const opt of group.options) {
        if (opt && opt.enabled) {
          attrs.push(opt.name)
        }
      }
    }
  }
  return attrs
})

// Map URL
const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (typeof lat === 'number' && typeof lng === 'number' && Number.isFinite(lat) && Number.isFinite(lng)) {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
  }
  const addr = cleanString(b.value?.address)
  if (addr) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(addr)}&z=15&output=embed`
  }
  return ''
})

const directionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (typeof lat === 'number' && typeof lng === 'number' && Number.isFinite(lat) && Number.isFinite(lng)) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  }
  const addr = cleanString(b.value?.address)
  if (addr) {
    return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(addr)}`
  }
  return 'https://maps.google.com'
})
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-800 antialiased selection:bg-rose-100 selection:text-rose-900" style="--brand: #e11d48; --brand-dark: #be123c; --brand-soft: #fff1f2; --brand-ink: #9f1239;">
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-rose-600 focus:shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-serif text-xl sm:text-2xl font-medium tracking-tight text-stone-900 hover:text-rose-700 transition-colors">
          {{ bizTitle }}
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-stone-900 transition-colors">About</a>
          <a href="#services" class="hover:text-stone-900 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-stone-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-stone-900 transition-colors">Hours</a>
          <a href="#location" class="hover:text-stone-900 transition-colors">Location</a>
          <a href="#faq" class="hover:text-stone-900 transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="inline-flex items-center gap-2 text-sm font-medium text-stone-700 hover:text-rose-700 transition-colors">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>{{ bizPhone }}</span>
          </a>
          <UButton as="a" href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-5 py-2.5 rounded-full transition-all shadow-xs">
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 transition-colors"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <nav class="flex flex-col space-y-3 font-medium text-stone-700">
          <a href="#about" class="py-2 hover:text-rose-700 transition-colors" @click="closeMobileMenu">About</a>
          <a href="#services" class="py-2 hover:text-rose-700 transition-colors" @click="closeMobileMenu">Services</a>
          <a href="#reviews" class="py-2 hover:text-rose-700 transition-colors" @click="closeMobileMenu">Reviews</a>
          <a href="#hours" class="py-2 hover:text-rose-700 transition-colors" @click="closeMobileMenu">Hours</a>
          <a href="#location" class="py-2 hover:text-rose-700 transition-colors" @click="closeMobileMenu">Location</a>
          <a href="#faq" class="py-2 hover:text-rose-700 transition-colors" @click="closeMobileMenu">FAQ</a>
          <a href="#contact" class="py-2 hover:text-rose-700 transition-colors" @click="closeMobileMenu">Contact</a>
        </nav>
        <div class="pt-2 flex flex-col gap-3">
          <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="inline-flex items-center justify-center gap-2 w-full py-3 border border-stone-200 rounded-xl text-stone-800 font-medium">
            <UIcon name="i-lucide-phone" class="size-4 text-rose-600" />
            <span>{{ bizPhone }}</span>
          </a>
          <UButton as="a" href="#contact" class="w-full justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3 rounded-xl" @click="closeMobileMenu">
            Book Appointment
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative py-20 lg:py-32 overflow-hidden bg-stone-50 border-b border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-rose-50 border border-rose-100 text-rose-800 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-sparkles" class="size-3.5" />
                <span>{{ bizCategory }} in {{ bizCity }}</span>
              </div>
              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-normal tracking-tight text-stone-900 text-balance">
                {{ bizTitle }}
              </h1>
              <p class="text-lg sm:text-xl text-stone-600 font-normal leading-relaxed text-pretty max-w-2xl">
                Experience expert styling, premium treatments, and personalized care designed to highlight your natural elegance. Rated {{ bizRating }} stars by over {{ bizReviewCount }} satisfied clients.
              </p>
              <div class="flex flex-wrap items-center gap-4 pt-2">
                <UButton as="a" href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-8 py-3.5 rounded-full shadow-sm transition-all text-base">
                  Book an Appointment
                </UButton>
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-6 py-3.5 rounded-full border border-stone-300 font-medium text-stone-700 hover:bg-stone-100 transition-colors text-base">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-rose-600" />
                  <span>Get Directions</span>
                </a>
              </div>
              <div v-if="bizRating && bizReviewCount" class="pt-6 flex items-center gap-3 text-sm text-stone-500 border-t border-stone-200/80">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                </div>
                <span class="font-semibold text-stone-900">{{ bizRating }}/5.0</span>
                <span>•</span>
                <span>Based on {{ bizReviewCount }} Google Reviews</span>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-3xl overflow-hidden shadow-xl aspect-4/5 bg-stone-200">
                <img
                  v-if="bizThumbnail"
                  :src="bizThumbnail"
                  :alt="bizTitle"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center bg-stone-100 text-stone-400 p-6 text-center">
                  <UIcon name="i-lucide-image" class="size-16 mb-2 stroke-1" />
                  <span class="text-sm font-medium">{{ bizTitle }}</span>
                </div>
                <div class="absolute inset-0 ring-1 ring-inset ring-black/10 rounded-3xl pointer-events-none"></div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Quick Facts Bar -->
      <section class="bg-stone-900 text-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x divide-stone-800/80 [&:nth-child(odd)]:border-l-0">
            <div class="px-4">
              <div class="text-rose-400 mb-1 flex justify-center">
                <UIcon name="i-lucide-star" class="size-6" />
              </div>
              <div class="text-2xl font-serif font-semibold">{{ bizRating }} / 5.0</div>
              <div class="text-xs text-stone-400 mt-1 uppercase tracking-wider">Client Rating</div>
            </div>
            <div class="px-4">
              <div class="text-rose-400 mb-1 flex justify-center">
                <UIcon name="i-lucide-message-square" class="size-6" />
              </div>
              <div class="text-2xl font-serif font-semibold">{{ bizReviewCount }}+</div>
              <div class="text-xs text-stone-400 mt-1 uppercase tracking-wider">Verified Reviews</div>
            </div>
            <div class="px-4">
              <div class="text-rose-400 mb-1 flex justify-center">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div class="text-2xl font-serif font-semibold">{{ bizCity }}</div>
              <div class="text-xs text-stone-400 mt-1 uppercase tracking-wider">Prime Location</div>
            </div>
            <div class="px-4">
              <div class="text-rose-400 mb-1 flex justify-center">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div class="text-2xl font-serif font-semibold">Open Daily</div>
              <div class="text-xs text-stone-400 mt-1 uppercase tracking-wider">{{ todayString || '10:30 AM - 8:30 PM' }}</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-rose-600 font-semibold text-xs tracking-widest uppercase">About Our Salon</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-normal text-stone-900 tracking-tight">
              Dedicated to beauty, care, and professional excellence
            </h2>
            <p class="text-stone-600 text-lg leading-relaxed font-normal">
              Located in the heart of {{ bizCity }} at {{ bizAddress }}, {{ bizTitle }} provides exceptional beauty salon services tailored to your unique style. Our skilled professionals are committed to delivering meticulous styling, hair treatments, and personal care in a welcoming, sophisticated environment.
            </p>
          </div>

          <div v-if="enabledAttributes.length > 0" class="max-w-4xl mx-auto bg-stone-50 border border-stone-200 rounded-3xl p-8">
            <h3 class="font-serif text-xl font-medium text-stone-900 mb-4 text-center">Salon Amenities & Accessibility</h3>
            <div class="flex flex-wrap justify-center gap-3">
              <span v-for="attr in enabledAttributes" :key="attr" class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-white border border-stone-200 text-stone-700 text-sm font-medium shadow-2xs">
                <UIcon name="i-lucide-check-circle-2" class="size-4 text-rose-600" />
                <span>{{ attr }}</span>
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-24 bg-stone-50 border-t border-b border-stone-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-rose-600 font-semibold text-xs tracking-widest uppercase">Our Offerings</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-normal text-stone-900 tracking-tight">
              Signature Beauty & Styling Services
            </h2>
            <p class="text-stone-600 text-lg leading-relaxed">
              Explore our professional range of beauty treatments crafted to enhance your natural look and provide a relaxing, premium salon experience.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white rounded-3xl p-8 border border-stone-200 shadow-xs flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-2xl bg-rose-50 text-rose-600 flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-scissors" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-medium text-stone-900 mb-3">Hair Styling & Treatments</h3>
                <p class="text-stone-600 text-sm leading-relaxed mb-6">
                  From precision haircuts and vibrant coloring to nourishing treatments and voluminous blow-dries tailored by experienced stylists.
                </p>
              </div>
              <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-rose-600 hover:text-rose-700">
                <span>Book Service</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
            </div>

            <div class="bg-white rounded-3xl p-8 border border-stone-200 shadow-xs flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-2xl bg-rose-50 text-rose-600 flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-sparkles" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-medium text-stone-900 mb-3">Signature Makeup</h3>
                <p class="text-stone-600 text-sm leading-relaxed mb-6">
                  Professional makeup artistry for bridal occasions, celebrations, and special events designed to complement your individual facial structure.
                </p>
              </div>
              <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-rose-600 hover:text-rose-700">
                <span>Book Service</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
            </div>

            <div class="bg-white rounded-3xl p-8 border border-stone-200 shadow-xs flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-2xl bg-rose-50 text-rose-600 flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-heart" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-medium text-stone-900 mb-3">Personal Care & Grooming</h3>
                <p class="text-stone-600 text-sm leading-relaxed mb-6">
                  Comprehensive grooming essentials including manicures, nail styling, and relaxing self-care sessions in an inviting ambiance.
                </p>
              </div>
              <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-rose-600 hover:text-rose-700">
                <span>Book Service</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-rose-600 font-semibold text-xs tracking-widest uppercase">Why Choose Us</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-normal text-stone-900 tracking-tight">
                Trusted by thousands of clients in {{ bizCity }}
              </h2>
              <p class="text-stone-600 text-base leading-relaxed">
                With a stellar rating of {{ bizRating }} from over {{ bizReviewCount }} verified reviews, our dedication to client satisfaction and technical expertise sets our salon apart.
              </p>
              <div class="pt-2">
                <UButton as="a" href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-6 py-3 rounded-full transition-all">
                  Schedule Your Visit
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="p-6 rounded-3xl bg-stone-50 border border-stone-200">
                <div class="size-10 rounded-xl bg-white shadow-xs text-rose-600 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-award" class="size-5" />
                </div>
                <h3 class="font-serif text-lg font-medium text-stone-900 mb-2">Skilled Specialists</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Experienced professionals dedicated to delivering precise styling and attentive consultations.
                </p>
              </div>

              <div class="p-6 rounded-3xl bg-stone-50 border border-stone-200">
                <div class="size-10 rounded-xl bg-white shadow-xs text-rose-600 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-star" class="size-5" />
                </div>
                <h3 class="font-serif text-lg font-medium text-stone-900 mb-2">High Client Rating</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Consistently rated 4.8 out of 5 stars across hundreds of verified Google reviews.
                </p>
              </div>

              <div class="p-6 rounded-3xl bg-stone-50 border border-stone-200">
                <div class="size-10 rounded-xl bg-white shadow-xs text-rose-600 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                </div>
                <h3 class="font-serif text-lg font-medium text-stone-900 mb-2">Convenient Location</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Easily accessible first-floor location at Interlace Rd, {{ bizCity }}.
                </p>
              </div>

              <div class="p-6 rounded-3xl bg-stone-50 border border-stone-200">
                <div class="size-10 rounded-xl bg-white shadow-xs text-rose-600 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-clock" class="size-5" />
                </div>
                <h3 class="font-serif text-lg font-medium text-stone-900 mb-2">Flexible Hours</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Open 7 days a week from morning until evening to fit your schedule.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-24 bg-stone-50 border-t border-stone-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-rose-600 font-semibold text-xs tracking-widest uppercase">Client Feedback</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-normal text-stone-900 tracking-tight">
              Selected reviews from our clients
            </h2>
            <p class="text-stone-600 text-lg leading-relaxed">
              Read authentic experiences shared by clients who have visited our salon.
            </p>
          </div>

          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(review, index) in reviewsList" :key="review.review_id || index" class="bg-white rounded-3xl p-8 border border-stone-200 shadow-xs flex flex-col justify-between">
              <div>
                <div class="flex items-center justify-between mb-4">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" :class="i <= (review.Rating || 5) ? 'fill-amber-400 text-amber-400' : 'text-stone-300'" />
                  </div>
                  <span class="text-xs text-stone-400">{{ review.When || 'Recent' }}</span>
                </div>
                <p class="text-stone-700 text-sm leading-relaxed mb-6 line-clamp-6 italic">
                  "{{ cleanString(review.Description || review.text_original) }}"
                </p>
              </div>
              <div class="flex items-center gap-3 pt-4 border-t border-stone-100">
                <UAvatar v-if="review.ProfilePicture" :src="review.ProfilePicture" :alt="review.Name || 'Client'" class="size-10 rounded-full" />
                <div v-else class="size-10 rounded-full bg-rose-100 text-rose-700 font-semibold flex items-center justify-center text-sm">
                  {{ (review.Name || 'C').charAt(0) }}
                </div>
                <div>
                  <div class="font-medium text-stone-900 text-sm">{{ review.Name || 'Valued Client' }}</div>
                  <div class="text-xs text-stone-400">Google Reviewer</div>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-stone-500 py-12">
            No reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-4">
              <span class="text-rose-600 font-semibold text-xs tracking-widest uppercase">Availability</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-normal text-stone-900 tracking-tight">
                Opening Hours
              </h2>
              <p class="text-stone-600 text-base leading-relaxed">
                We are open every day of the week to accommodate your schedule. Plan your visit accordingly or contact us to book your preferred time slot.
              </p>
              <div class="pt-4">
                <UButton as="a" href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-6 py-3 rounded-full transition-all">
                  Book Appointment
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7 bg-stone-50 border border-stone-200 rounded-3xl p-8">
              <div v-if="b?.open_hours && typeof b.open_hours === 'object'" class="space-y-4">
                <div v-for="(hoursArr, day) in b.open_hours" :key="day" class="flex items-center justify-between py-3 border-b border-stone-200/60 last:border-b-0">
                  <span class="font-medium text-stone-900">{{ day }}</span>
                  <span class="text-stone-600 text-sm font-medium">
                    {{ Array.isArray(hoursArr) ? hoursArr.join(', ') : hoursArr }}
                  </span>
                </div>
              </div>
              <div v-else class="text-stone-500 text-center py-6">
                Hours information currently unavailable.
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 bg-stone-50 border-t border-stone-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-rose-600 font-semibold text-xs tracking-widest uppercase">Find Us</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-normal text-stone-900 tracking-tight">
              Visit our salon in {{ bizCity }}
            </h2>
            <p class="text-stone-600 text-lg leading-relaxed">
              {{ bizAddress }}
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-4 space-y-6 bg-white p-8 rounded-3xl border border-stone-200 shadow-xs">
              <div class="flex items-start gap-4">
                <div class="size-10 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center shrink-0 mt-1">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                </div>
                <div>
                  <h3 class="font-medium text-stone-900 mb-1">Address</h3>
                  <p class="text-stone-600 text-sm leading-relaxed">{{ bizAddress }}</p>
                </div>
              </div>

              <div v-if="bizPhone" class="flex items-start gap-4">
                <div class="size-10 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center shrink-0 mt-1">
                  <UIcon name="i-lucide-phone" class="size-5" />
                </div>
                <div>
                  <h3 class="font-medium text-stone-900 mb-1">Phone</h3>
                  <a :href="`tel:${bizPhone}`" class="text-stone-600 text-sm hover:text-rose-600 transition-colors">{{ bizPhone }}</a>
                </div>
              </div>

              <div class="pt-4">
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-2 w-full bg-stone-900 hover:bg-stone-800 text-white font-medium py-3 px-6 rounded-xl transition-colors text-sm">
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-8 rounded-3xl overflow-hidden border border-stone-200 shadow-xs h-[400px] bg-stone-200">
              <iframe
                v-if="mapEmbedUrl"
                :src="mapEmbedUrl"
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="Salon Location Map"
              ></iframe>
              <div v-else class="w-full h-full flex items-center justify-center text-stone-400">
                <span>Map unavailable</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="text-rose-600 font-semibold text-xs tracking-widest uppercase">FAQ</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-normal text-stone-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-stone-600 text-lg">
              Find quick answers about our services, booking process, and location.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-stone-50 border border-stone-200 rounded-2xl p-6 open:bg-white open:shadow-xs transition-all">
              <summary class="font-serif text-lg font-medium text-stone-900 cursor-pointer flex items-center justify-between">
                <span>How can I book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                You can book an appointment by calling us directly at {{ bizPhone }} or by using the contact form on this page to send us a message.
              </p>
            </details>

            <details class="group bg-stone-50 border border-stone-200 rounded-2xl p-6 open:bg-white open:shadow-xs transition-all">
              <summary class="font-serif text-lg font-medium text-stone-900 cursor-pointer flex items-center justify-between">
                <span>What are your opening hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                We are open 7 days a week, typically from 10:30 AM to 8:30 PM. Check our opening hours section above for detailed daily schedules.
              </p>
            </details>

            <details class="group bg-stone-50 border border-stone-200 rounded-2xl p-6 open:bg-white open:shadow-xs transition-all">
              <summary class="font-serif text-lg font-medium text-stone-900 cursor-pointer flex items-center justify-between">
                <span>Where is the salon located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                We are located at {{ bizAddress }}. You can easily find us using Google Maps or contact us for precise directions.
              </p>
            </details>

            <details class="group bg-stone-50 border border-stone-200 rounded-2xl p-6 open:bg-white open:shadow-xs transition-all">
              <summary class="font-serif text-lg font-medium text-stone-900 cursor-pointer flex items-center justify-between">
                <span>Are walk-ins welcome?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                While walk-ins are accommodated when possible, we recommend booking in advance to ensure your preferred time and stylist are available.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact & Booking Section -->
      <section id="contact" class="py-24 bg-stone-50 border-t border-stone-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-rose-600 font-semibold text-xs tracking-widest uppercase">Get In Touch</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-normal text-stone-900 tracking-tight">
              Book your appointment or send an enquiry
            </h2>
            <p class="text-stone-600 text-lg leading-relaxed">
              Contact us via phone or use the form below to prepare your message.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-8">
              <div class="bg-white rounded-3xl p-8 border border-stone-200 shadow-xs space-y-6">
                <h3 class="font-serif text-xl font-medium text-stone-900">Contact Information</h3>
                
                <div class="space-y-4">
                  <div v-if="bizPhone" class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <div class="text-xs text-stone-400 uppercase tracking-wider font-semibold">Phone</div>
                      <a :href="`tel:${bizPhone}`" class="text-stone-800 font-medium hover:text-rose-600 transition-colors">{{ bizPhone }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <div class="text-xs text-stone-400 uppercase tracking-wider font-semibold">Location</div>
                      <p class="text-stone-800 text-sm leading-relaxed">{{ bizAddress }}</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <div class="text-xs text-stone-400 uppercase tracking-wider font-semibold">Hours</div>
                      <p class="text-stone-800 text-sm leading-relaxed">{{ todayString || 'Open daily 10:30 AM - 8:30 PM' }}</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7 bg-white rounded-3xl p-8 sm:p-12 border border-stone-200 shadow-xs">
              <form class="space-y-6" @submit.prevent="handleContactSubmit">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input id="website" v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-medium text-stone-700">Your Name <span class="text-rose-600">*</span></label>
                    <input
                      id="name"
                      v-model="form.name"
                      type="text"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="Enter your name"
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:border-rose-500 text-stone-900 text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-medium text-stone-700">Email Address <span class="text-rose-600">*</span></label>
                    <input
                      id="email"
                      v-model="form.email"
                      type="email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="name@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:border-rose-500 text-stone-900 text-sm"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-medium text-stone-700">Phone Number (Optional)</label>
                  <input
                    id="phone"
                    v-model="form.phone"
                    type="tel"
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 300 0000000"
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:border-rose-500 text-stone-900 text-sm"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-medium text-stone-700">Message / Service Requested <span class="text-rose-600">*</span></label>
                  <textarea
                    id="message"
                    v-model="form.message"
                    required
                    rows="4"
                    maxlength="2000"
                    placeholder="Tell us what service you would like to book or inquire about..."
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:border-rose-500 text-stone-900 text-sm resize-y"
                  ></textarea>
                </div>

                <div>
                  <button
                    type="submit"
                    class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3.5 px-6 rounded-xl transition-all shadow-sm flex items-center justify-center gap-2 text-base cursor-pointer min-h-[44px]"
                  >
                    <span>Send Message via Email App</span>
                    <UIcon name="i-lucide-send" class="size-4" />
                  </button>
                  <p class="mt-3 text-xs text-stone-500 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div v-if="formMessage" aria-live="polite" class="p-4 rounded-xl text-sm" :class="formStatus === 'error' ? 'bg-red-50 text-red-700 border border-red-200' : 'bg-emerald-50 text-emerald-700 border border-emerald-200'">
                  {{ formMessage }}
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 mb-12">
          <div class="md:col-span-2 space-y-4">
            <span class="font-serif text-xl font-medium text-white tracking-tight">{{ bizTitle }}</span>
            <p class="text-sm text-stone-400 max-w-md leading-relaxed">
              Professional {{ bizCategory.toLowerCase() }} located in {{ bizCity }}. Dedicated to providing exceptional styling, beauty treatments, and personal care.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="text-white font-medium text-sm uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-white font-medium text-sm uppercase tracking-wider">Contact</h4>
            <ul class="space-y-2 text-sm">
              <li v-if="bizPhone">
                <a :href="`tel:${bizPhone}`" class="hover:text-white transition-colors">{{ bizPhone }}</a>
              </li>
              <li>{{ bizAddress }}</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs">
          <p>&copy; {{ new Date().getFullYear() }} {{ bizTitle }}. All rights reserved.</p>
          <div class="flex items-center gap-4">
            <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">Google Maps</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-stone-200 p-4 pb-[env(safe-area-inset-bottom)] flex items-center gap-3 shadow-lg">
      <a
        v-if="bizPhone"
        :href="`tel:${bizPhone}`"
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl border border-stone-300 font-medium text-stone-800 text-sm bg-white"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-rose-600" />
        <span>Call Now</span>
      </a>
      <UButton
        as="a"
        href="#contact"
        class="flex-1 justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3 px-4 rounded-xl text-sm"
      >
        Book Now
      </UButton>
    </div>
  </div>
</template>
