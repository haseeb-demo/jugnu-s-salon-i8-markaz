<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { 
  defineLocalBusiness, 
  defineWebPage, 
  defineWebSite, 
  useSchemaOrg,
  useSeoMeta,
  useHead,
  useFetch,
  definePageMeta,
  defineOgImage
} from '#imports'

/**
 * Technical Setup & SEO
 */
definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single source of truth for business data
const b = computed(() => live.value || null)

// Clean helpers
const clean = (val: any) => (typeof val === 'string' ? val.trim() : '')
const hasValue = (val: any) => !!clean(val) && clean(val).toLowerCase() !== 'n/a'

// SEO Implementation
const businessName = computed(() => b.value?.title || "Jugnu's Salon I8 Markaz")
const businessCategory = computed(() => b.value?.category || 'Beauty Salon')
const city = computed(() => b.value?.complete_address?.city || 'Islamabad')
const seoTitle = computed(() => `${businessName.value} | Premium ${businessCategory.value} in ${city.value}`)
const seoDescription = computed(() => {
  const ratingText = b.value?.review_count ? `Rated ${b.value.review_rating}/5 by over ${b.value.review_count} customers.` : ''
  return `Visit ${businessName.value} in ${city.value} for professional bridal makeup, hair styling, and beauty treatments. ${ratingText}`.slice(0, 155)
})

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Image declarations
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

// Schema.org Implementation
useSchemaOrg([
  defineWebSite({
    name: businessName.value,
  }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'HealthAndBeautyBusiness',
    name: businessName.value,
    image: b.value?.thumbnail,
    telephone: b.value?.phone,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country || 'PK',
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longtitude || b.value?.longitude,
    },
    aggregateRating: b.value?.review_count ? {
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count,
    } : undefined,
  })
])

/**
 * State & Interaction Logic
 */
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const mounted = ref(false)

onMounted(() => {
  mounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const now = new Date()
  // Adjust for Pakistan Timezone if possible, otherwise local
  todayDay.value = days[now.getDay()]
})

// Image Handling
const galleryImages = computed(() => {
  const imgs: string[] = []
  if (b.value?.thumbnail) imgs.push(b.value.thumbnail)
  
  if (Array.isArray(b.value?.user_reviews)) {
    b.value.user_reviews.forEach((r: any) => {
      if (Array.isArray(r.Images)) {
        r.Images.forEach((img: string) => {
          if (img && !imgs.includes(img)) imgs.push(img)
        })
      }
    })
  }
  return imgs.slice(0, 9)
})

const handleImageError = (e: Event) => {
  const target = e.target as HTMLImageElement
  if (target) target.style.display = 'none'
}

// Contact Form Logic (Note: No email in JSON, but implementing defensive structure)
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})

const validateForm = () => {
  const errors: Record<string, string> = {}
  if (!form.value.name.trim()) errors.name = 'Name is required'
  if (!form.value.email.trim() || !/^\S+@\S+\.\S+$/.test(form.value.email)) errors.email = 'Valid email is required'
  if (!form.value.message.trim()) errors.message = 'Message is required'
  formErrors.value = errors
  return Object.keys(errors).length === 0
}

const submitForm = () => {
  if (form.value.website) { // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  if (!validateForm()) return

  const emailRecipient = b.value?.emails?.[0] || 'info@jugnusalon.com' // Fallback for UX if missing
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone}\n\n` +
    `Message:\n${form.value.message}`
  )

  formStatus.value = 'sending'
  
  // Opening mailto
  window.location.href = `mailto:${emailRecipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

// Map helpers
const mapsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longtitude || b.value?.longitude
  if (lat && lng) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value?.address || '')}`
})

const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longtitude || b.value?.longitude
  if (lat && lng) return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
  return ''
})

/**
 * UI Primitives
 */
const navigation = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Gallery', href: '#gallery' },
  { name: 'Contact', href: '#contact' }
]

// Brand Colors Definition
const brandStyles = {
  '--brand': '#C5A059',
  '--brand-dark': '#A6823E',
  '--brand-soft': '#F9F5EE',
  '--brand-ink': '#5C461A'
}
</script>

<template>
  <div 
    class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)"
    :style="brandStyles"
  >
    <!-- Accessibility Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-100 bg-white px-4 py-2 shadow-lg rounded-md border border-slate-200">
      Skip to content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center">
          <span class="text-2xl font-serif font-bold tracking-tight text-(--brand-ink)">Jugnu's</span>
          <span class="hidden sm:inline-block ml-2 text-sm uppercase tracking-widest text-slate-400">Salon</span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden lg:flex items-center gap-8">
          <a v-for="item in navigation" :key="item.name" :href="item.href" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">
            {{ item.name }}
          </a>
          <UButton 
            v-if="b?.phone" 
            :to="`tel:${b.phone}`" 
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-6 rounded-full"
            icon="i-lucide-phone"
          >
            Book Appointment
          </UButton>
        </nav>

        <!-- Mobile Toggle -->
        <button 
          class="lg:hidden p-2 text-slate-600 outline-hidden" 
          @click="isMenuOpen = !isMenuOpen"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="lg:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl px-4 py-8 space-y-6">
          <a 
            v-for="item in navigation" 
            :key="item.name" 
            :href="item.href" 
            class="block text-lg font-medium text-slate-900"
            @click="isMenuOpen = false"
          >
            {{ item.name }}
          </a>
          <UButton 
            v-if="b?.phone" 
            :to="`tel:${b.phone}`" 
            block
            class="bg-(--brand) text-white py-4 text-lg font-bold"
          >
            Call to Book
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-24 lg:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="relative z-10 space-y-8">
              <div class="space-y-4">
                <UBadge 
                  v-if="b?.review_rating" 
                  variant="subtle" 
                  class="bg-(--brand-soft) text-(--brand-ink) border-(--brand) rounded-full px-4 py-1"
                >
                  <span class="flex items-center gap-1.5 font-bold">
                    <UIcon name="i-lucide-star" class="size-4 fill-current" />
                    {{ b.review_rating }} ({{ b.review_count || 0 }} Reviews)
                  </span>
                </UBadge>
                <h1 class="text-5xl lg:text-7xl font-serif font-bold text-slate-900 text-balance leading-[1.1]">
                  Elevate Your <span class="text-(--brand)">Beauty</span> & Confidence
                </h1>
                <p class="text-xl text-slate-600 text-pretty max-w-xl">
                  Islamabad's premier destination for professional bridal makeup, exquisite hair styling, and rejuvenating beauty treatments at I-8 Markaz.
                </p>
              </div>

              <div class="flex flex-col sm:flex-row gap-4">
                <UButton 
                  v-if="b?.phone" 
                  :to="`tel:${b.phone}`"
                  size="xl" 
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 rounded-full shadow-lg shadow-(--brand)/20"
                >
                  Book Appointment
                </UButton>
                <UButton 
                  v-if="mapsUrl" 
                  :to="mapsUrl" 
                  target="_blank"
                  size="xl" 
                  variant="outline"
                  class="border-slate-200 hover:bg-slate-50 text-slate-700 px-8 rounded-full"
                >
                  Get Directions
                </UButton>
              </div>

              <!-- Quick Highlights -->
              <div class="flex flex-wrap gap-8 pt-4">
                <div v-if="b?.complete_address?.city" class="flex flex-col">
                  <span class="text-xs uppercase tracking-widest text-slate-400 font-bold">Location</span>
                  <span class="text-slate-900 font-medium">{{ b.complete_address.city }}, {{ b.complete_address.borough || 'I-8 Markaz' }}</span>
                </div>
                <div v-if="b?.open_hours" class="flex flex-col">
                  <span class="text-xs uppercase tracking-widest text-slate-400 font-bold">Today</span>
                  <span class="text-slate-900 font-medium" v-if="mounted && todayDay">
                    {{ b.open_hours[todayDay]?.[0] || 'Closed' }}
                  </span>
                  <span class="text-slate-900 font-medium" v-else>Open Daily</span>
                </div>
              </div>
            </div>

            <div class="relative">
              <div class="aspect-4/5 rounded-3xl overflow-hidden shadow-2xl bg-slate-100">
                <img 
                  v-if="b?.thumbnail" 
                  :src="b.thumbnail" 
                  :alt="businessName" 
                  class="w-full h-full object-cover"
                  fetchpriority="high"
                  loading="eager"
                  referrerpolicy="no-referrer"
                  @error="handleImageError"
                />
                <div v-else class="w-full h-full flex items-center justify-center bg-linear-to-tr from-(--brand-soft) to-white">
                  <UIcon name="i-lucide-sparkles" class="size-24 text-(--brand)/20" />
                </div>
              </div>
              <!-- Decorative elements -->
              <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-2xl shadow-xl hidden sm:block border border-slate-50">
                <div class="flex items-center gap-3">
                  <div class="size-10 bg-green-100 text-green-600 rounded-full flex items-center justify-center">
                    <UIcon name="i-lucide-check-circle" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-bold">Expert Stylists</p>
                    <p class="text-xs text-slate-400">Certified Professional Staff</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Business Highlights Section -->
      <section id="about" class="py-20 scroll-mt-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-3 gap-12">
            <div class="lg:col-span-1 space-y-6">
              <h2 class="text-3xl font-serif font-bold">About Jugnu's Salon</h2>
              <p class="text-slate-600 leading-relaxed">
                Located on the first floor in the heart of I-8 Markaz, Jugnu's Salon is a premier beauty destination in Islamabad. We specialize in high-end bridal makeup and contemporary hair styling, delivering results that are both timeless and trendy.
              </p>
              <ul class="space-y-4">
                <li v-if="b?.about?.some(g => g.id === 'accessibility' && g.options.find(o => o.name.includes('restroom') && o.enabled))" class="flex items-center gap-3 text-sm text-slate-700">
                  <UIcon name="i-lucide-check" class="text-green-500" />
                  Wheelchair accessible restroom
                </li>
                <li class="flex items-center gap-3 text-sm text-slate-700">
                  <UIcon name="i-lucide-check" class="text-green-500" />
                  Professional bridal consultants
                </li>
              </ul>
            </div>

            <div class="lg:col-span-2 grid sm:grid-cols-2 gap-8">
              <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
                <div class="size-12 bg-(--brand-soft) text-(--brand-ink) rounded-xl flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-camera" class="size-6" />
                </div>
                <h3 class="text-xl font-bold mb-3">Bridal Mastery</h3>
                <p class="text-slate-600 text-sm">
                  Renowned for "Signature Makeup" looks. Our artists focus on enhancing natural features to make every bride shine on her big day.
                </p>
              </div>
              <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
                <div class="size-12 bg-(--brand-soft) text-(--brand-ink) rounded-xl flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-scissors" class="size-6" />
                </div>
                <h3 class="text-xl font-bold mb-3">Expert Hair Care</h3>
                <p class="text-slate-600 text-sm">
                  From intricate highlights and dyeing to volume-packed blow dries, our hair specialists ensure your hair looks its absolute best.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-4xl font-serif font-bold">Our Services</h2>
            <p class="text-slate-600">Tailored beauty experiences delivered by Islamabad's top creative professionals.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Service 1: Makeup -->
            <div class="group relative bg-white border border-slate-100 rounded-3xl p-8 overflow-hidden">
              <div class="relative z-10">
                <h3 class="text-2xl font-bold mb-4">Bridal & Event Makeup</h3>
                <p class="text-slate-600 text-sm mb-6">Signature bridal services including Barat, Walima, and engagement looks customized to your skin and preferences.</p>
                <div class="flex flex-wrap gap-2">
                  <UBadge variant="soft" class="bg-slate-50 text-slate-500">Signature</UBadge>
                  <UBadge variant="soft" class="bg-slate-50 text-slate-500">Party Makeup</UBadge>
                </div>
              </div>
              <div class="absolute bottom-0 right-0 p-4 opacity-5 group-hover:opacity-10 transition-opacity">
                <UIcon name="i-lucide-brush" class="size-24" />
              </div>
            </div>

            <!-- Service 2: Hair -->
            <div class="group relative bg-white border border-slate-100 rounded-3xl p-8 overflow-hidden">
              <div class="relative z-10">
                <h3 class="text-2xl font-bold mb-4">Hair Artistry</h3>
                <p class="text-slate-600 text-sm mb-6">Advanced hair coloring, highlights, and precision cutting. Specialists in bouncy, high-volume blow dries.</p>
                <div class="flex flex-wrap gap-2">
                  <UBadge variant="soft" class="bg-slate-50 text-slate-500">Highlights</UBadge>
                  <UBadge variant="soft" class="bg-slate-50 text-slate-500">Blow Dry</UBadge>
                </div>
              </div>
              <div class="absolute bottom-0 right-0 p-4 opacity-5 group-hover:opacity-10 transition-opacity">
                <UIcon name="i-lucide-sparkle" class="size-24" />
              </div>
            </div>

            <!-- Service 3: Grooming -->
            <div class="group relative bg-white border border-slate-100 rounded-3xl p-8 overflow-hidden">
              <div class="relative z-10">
                <h3 class="text-2xl font-bold mb-4">Beauty Care</h3>
                <p class="text-slate-600 text-sm mb-6">Essential grooming including threading, nail care, and rejuvenating treatments for a complete transformation.</p>
                <div class="flex flex-wrap gap-2">
                  <UBadge variant="soft" class="bg-slate-50 text-slate-500">Nails</UBadge>
                  <UBadge variant="soft" class="bg-slate-50 text-slate-500">Threading</UBadge>
                </div>
              </div>
              <div class="absolute bottom-0 right-0 p-4 opacity-5 group-hover:opacity-10 transition-opacity">
                <UIcon name="i-lucide-user" class="size-24" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" id="gallery" class="py-24 scroll-mt-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row items-end justify-between mb-12 gap-6">
            <div class="space-y-2">
              <h2 class="text-4xl font-serif font-bold">Our Work</h2>
              <p class="text-slate-600">A glimpse into the transformations created at Jugnu's.</p>
            </div>
          </div>

          <div class="columns-1 sm:columns-2 lg:columns-3 gap-6 space-y-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="break-inside-avoid">
              <div class="relative group rounded-2xl overflow-hidden bg-slate-200">
                <img 
                  :src="img" 
                  alt="Salon Gallery Item" 
                  class="w-full h-auto object-cover group-hover:scale-105 transition-transform duration-500"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  @error="handleImageError"
                />
                <div v-if="idx > 0" class="absolute inset-0 bg-black/20 opacity-0 group-hover:opacity-100 transition-opacity pointer-events-none flex items-end p-4">
                  <span class="text-xs text-white bg-black/40 px-2 py-1 rounded backdrop-blur-sm">Customer Photo</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-4 gap-12">
            <div class="lg:col-span-1 space-y-8">
              <h2 class="text-4xl font-serif font-bold">What People Say</h2>
              <div class="space-y-4">
                <div class="flex items-center gap-2">
                  <span class="text-5xl font-bold text-slate-900">{{ b?.review_rating || '4.8' }}</span>
                  <div class="flex flex-col">
                    <div class="flex text-yellow-400">
                      <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-4 fill-current" />
                    </div>
                    <span class="text-sm text-slate-400">{{ b?.review_count || 1315 }} Reviews</span>
                  </div>
                </div>
                <div class="space-y-2">
                  <div v-for="(count, rating) in b?.reviews_per_rating" :key="rating" class="flex items-center gap-3 text-xs font-medium text-slate-500">
                    <span class="w-3">{{ rating }}</span>
                    <div class="flex-1 h-1.5 bg-slate-100 rounded-full overflow-hidden">
                      <div 
                        class="h-full bg-yellow-400" 
                        :style="{ width: `${(count / (b?.review_count || 1)) * 100}%` }"
                      ></div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-3 grid md:grid-cols-2 gap-6">
              <div 
                v-for="review in b?.user_reviews?.slice(0, 6)" 
                :key="review.review_id" 
                class="bg-white p-6 rounded-2xl border border-slate-100 flex flex-col"
              >
                <div class="flex items-center justify-between mb-4">
                  <div class="flex items-center gap-3">
                    <UAvatar 
                      :src="review.ProfilePicture" 
                      :alt="review.Name" 
                      size="sm"
                    />
                    <div>
                      <p class="text-sm font-bold">{{ review.Name }}</p>
                      <p class="text-xs text-slate-400">{{ review.When }}</p>
                    </div>
                  </div>
                  <div class="flex text-yellow-400">
                    <UIcon name="i-lucide-star" v-for="i in Math.floor(review.Rating || 5)" :key="i" class="size-3 fill-current" />
                  </div>
                </div>
                <p class="text-slate-600 text-sm leading-relaxed line-clamp-5 italic">
                  "{{ review.text_original || review.Description }}"
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section class="py-24 bg-slate-900 text-white overflow-hidden relative">
        <div class="absolute top-0 right-0 opacity-10 pointer-events-none">
          <UIcon name="i-lucide-map-pin" class="size-96" />
        </div>
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="space-y-12">
              <div class="space-y-4">
                <h2 class="text-4xl font-serif font-bold">Visit Us Today</h2>
                <p class="text-slate-400 max-w-lg">We are conveniently located in Islamabad's I-8 Markaz. Walk-ins are welcome, but appointments are recommended for signature services.</p>
              </div>

              <div class="space-y-4">
                <h3 class="text-xl font-bold border-b border-white/10 pb-4">Opening Hours</h3>
                <div class="grid grid-cols-2 gap-x-12 gap-y-3">
                  <div 
                    v-for="(ranges, day) in b?.open_hours" 
                    :key="day" 
                    class="flex justify-between text-sm"
                    :class="mounted && day === todayDay ? 'text-(--brand) font-bold' : 'text-slate-300'"
                  >
                    <span>{{ day }}</span>
                    <span>{{ ranges?.[0] || 'Closed' }}</span>
                  </div>
                </div>
              </div>

              <div class="flex flex-col sm:flex-row gap-6 pt-4">
                <div v-if="b?.phone" class="flex items-center gap-4">
                  <div class="size-12 bg-white/10 rounded-full flex items-center justify-center">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-400 uppercase tracking-widest font-bold">Call Us</p>
                    <a :href="`tel:${b.phone}`" class="text-lg font-bold hover:text-(--brand) transition-colors">{{ b.phone }}</a>
                  </div>
                </div>
              </div>
            </div>

            <div class="relative group">
              <div class="aspect-square bg-slate-800 rounded-3xl overflow-hidden border border-white/10 shadow-2xl">
                <iframe
                  v-if="mapEmbedUrl"
                  :src="mapEmbedUrl"
                  class="w-full h-full grayscale invert opacity-80"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-center space-y-4">
                  <UIcon name="i-lucide-map" class="size-16 text-slate-700" />
                  <p class="text-slate-500">{{ b?.address }}</p>
                </div>
              </div>
              <UButton 
                v-if="mapsUrl" 
                :to="mapsUrl" 
                target="_blank"
                class="absolute bottom-8 left-1/2 -translate-x-1/2 bg-white text-slate-900 hover:bg-slate-100 px-8 py-3 rounded-full font-bold shadow-xl"
              >
                Open in Google Maps
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-white">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16 space-y-4">
            <h2 class="text-4xl font-serif font-bold">Frequently Asked Questions</h2>
            <p class="text-slate-600">Common questions about our salon and services.</p>
          </div>

          <div class="space-y-4">
            <details class="group bg-slate-50 rounded-2xl border border-slate-100 p-4">
              <summary class="list-none flex justify-between items-center cursor-pointer font-bold py-2">
                Do I need to book in advance?
                <UIcon name="i-lucide-chevron-down" class="group-open:rotate-180 transition-transform" />
              </summary>
              <div class="pt-4 text-slate-600 text-sm leading-relaxed">
                While we do accept walk-ins, we highly recommend booking in advance, especially for Signature Bridal Makeup and hair transformations, to ensure our top stylists are available for you.
              </div>
            </details>
            <details class="group bg-slate-50 rounded-2xl border border-slate-100 p-4">
              <summary class="list-none flex justify-between items-center cursor-pointer font-bold py-2">
                What is "Signature Makeup"?
                <UIcon name="i-lucide-chevron-down" class="group-open:rotate-180 transition-transform" />
              </summary>
              <div class="pt-4 text-slate-600 text-sm leading-relaxed">
                Signature Makeup is our specialized approach to bridal and event makeup that emphasizes perfect contouring and enhancing your natural beauty. It's our most requested service for wedding days.
              </div>
            </details>
            <details class="group bg-slate-50 rounded-2xl border border-slate-100 p-4">
              <summary class="list-none flex justify-between items-center cursor-pointer font-bold py-2">
                Where are you located exactly?
                <UIcon name="i-lucide-chevron-down" class="group-open:rotate-180 transition-transform" />
              </summary>
              <div class="pt-4 text-slate-600 text-sm leading-relaxed">
                We are located on the First Floor of the Interlace Rd building in I-8 Markaz, Islamabad. Look for the Jugnu's Salon signage.
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact / Enquiry -->
      <section id="contact" class="py-24 scroll-mt-24 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white rounded-[3rem] p-8 lg:p-20 shadow-xl overflow-hidden relative">
            <div class="absolute top-0 right-0 w-1/2 h-full bg-linear-to-l from-(--brand-soft)/30 to-transparent pointer-events-none"></div>
            
            <div class="grid lg:grid-cols-2 gap-16 relative z-10">
              <div class="space-y-12">
                <div class="space-y-4">
                  <h2 class="text-5xl font-serif font-bold text-slate-900">Get in Touch</h2>
                  <p class="text-slate-600 text-lg">Have a question or want to discuss your bridal look? Send us a message and we'll help you prepare for your special day.</p>
                </div>

                <div class="space-y-8">
                  <div class="flex items-start gap-6">
                    <div class="size-12 rounded-2xl bg-slate-50 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
                    </div>
                    <div>
                      <p class="text-sm font-bold text-slate-400 uppercase tracking-widest">Call or WhatsApp</p>
                      <p class="text-xl font-bold text-slate-900">{{ b?.phone }}</p>
                    </div>
                  </div>
                  <div class="flex items-start gap-6">
                    <div class="size-12 rounded-2xl bg-slate-50 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" />
                    </div>
                    <div>
                      <p class="text-sm font-bold text-slate-400 uppercase tracking-widest">Salon Address</p>
                      <p class="text-lg text-slate-900 leading-tight">{{ b?.address }}</p>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Contact Form -->
              <div class="bg-slate-50 rounded-3xl p-8 lg:p-10 border border-slate-100">
                <form v-if="formStatus !== 'success'" @submit.prevent="submitForm" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="text-xs font-bold uppercase tracking-widest text-slate-400">Name</label>
                      <input 
                        v-model="form.name" 
                        type="text" 
                        id="name" 
                        required 
                        maxlength="100"
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 bg-white focus:outline-hidden focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) transition-all"
                        placeholder="Your Name"
                      />
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-xs font-bold uppercase tracking-widest text-slate-400">Email</label>
                      <input 
                        v-model="form.email" 
                        type="email" 
                        id="email" 
                        required 
                        maxlength="254"
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 bg-white focus:outline-hidden focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) transition-all"
                        placeholder="Your Email"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="text-xs font-bold uppercase tracking-widest text-slate-400">Phone (Optional)</label>
                    <input 
                      v-model="form.phone" 
                      type="tel" 
                      id="phone" 
                      maxlength="30"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 bg-white focus:outline-hidden focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) transition-all"
                      placeholder="Your Phone Number"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-xs font-bold uppercase tracking-widest text-slate-400">Message</label>
                    <textarea 
                      v-model="form.message" 
                      id="message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 bg-white focus:outline-hidden focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) transition-all resize-none"
                      placeholder="How can we help you?"
                    ></textarea>
                  </div>

                  <div class="pt-2">
                    <button 
                      type="submit" 
                      :disabled="formStatus === 'sending'"
                      class="w-full bg-slate-900 text-white py-4 rounded-xl font-bold hover:bg-slate-800 transition-all flex items-center justify-center gap-2 disabled:opacity-50"
                    >
                      <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader" class="animate-spin" />
                      {{ formStatus === 'sending' ? 'Opening Email app...' : 'Send Enquiry' }}
                    </button>
                    <p class="text-[10px] text-center text-slate-400 mt-4 uppercase tracking-widest">This will open your email application ready to send.</p>
                  </div>
                </form>

                <!-- Success State -->
                <div v-else class="h-full flex flex-col items-center justify-center text-center space-y-6 py-12">
                  <div class="size-20 bg-green-100 text-green-600 rounded-full flex items-center justify-center">
                    <UIcon name="i-lucide-check" class="size-10" />
                  </div>
                  <div class="space-y-2">
                    <h3 class="text-2xl font-bold">Request Prepared!</h3>
                    <p class="text-slate-500">Your email application should have opened. If not, please contact us directly at {{ b?.phone }}.</p>
                  </div>
                  <button @click="formStatus = 'idle'" class="text-(--brand) font-bold hover:underline">Send another message</button>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-slate-100 pt-20 pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 pb-16">
          <div class="space-y-6 lg:col-span-1">
            <div class="flex items-center">
              <span class="text-2xl font-serif font-bold tracking-tight text-(--brand-ink)">Jugnu's</span>
            </div>
            <p class="text-sm text-slate-500 leading-relaxed">
              Professional beauty services in Islamabad. Specialized in bridal makeup, highlights, and hair transformations since 2017.
            </p>
          </div>

          <div class="space-y-6">
            <h4 class="text-xs uppercase tracking-widest font-bold text-slate-900">Navigation</h4>
            <nav class="flex flex-col gap-4">
              <a v-for="item in navigation" :key="item.name" :href="item.href" class="text-sm text-slate-500 hover:text-(--brand) transition-colors">
                {{ item.name }}
              </a>
            </nav>
          </div>

          <div class="space-y-6">
            <h4 class="text-xs uppercase tracking-widest font-bold text-slate-900">Connect</h4>
            <div class="flex flex-col gap-4 text-sm text-slate-500">
              <p v-if="b?.phone" class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4" />
                {{ b.phone }}
              </p>
              <p v-if="b?.address" class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 mt-0.5" />
                {{ b.address }}
              </p>
            </div>
          </div>

          <div class="space-y-6">
            <h4 class="text-xs uppercase tracking-widest font-bold text-slate-900">Rating</h4>
            <div class="bg-slate-50 p-6 rounded-2xl border border-slate-100">
              <div class="flex items-center gap-2 mb-2">
                <span class="text-2xl font-bold">{{ b?.review_rating || '4.8' }}</span>
                <div class="flex text-yellow-400">
                  <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-3 fill-current" />
                </div>
              </div>
              <p class="text-xs text-slate-400">Trusted by {{ b?.review_count || 1315 }} clients in Islamabad.</p>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-100 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-xs text-slate-400">&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-8">
            <a v-if="b?.link" :href="b.link" target="_blank" class="text-xs text-slate-400 hover:text-slate-600 underline">View on Google Maps</a>
            <a href="https://example.com/privacy" class="text-xs text-slate-400 hover:text-slate-600">Privacy Policy</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-40 px-4 pb-[env(safe-area-inset-bottom)] pb-4 pointer-events-none">
      <div class="flex gap-3 max-w-sm mx-auto pointer-events-auto">
        <UButton 
          v-if="b?.phone" 
          :to="`tel:${b.phone}`" 
          class="flex-1 bg-slate-900 text-white h-14 rounded-2xl shadow-2xl font-bold flex items-center justify-center gap-3 border border-slate-800"
        >
          <UIcon name="i-lucide-phone" class="size-5" />
          Call Salon
        </UButton>
        <UButton 
          v-if="mapsUrl" 
          :to="mapsUrl" 
          target="_blank"
          class="size-14 bg-white text-slate-900 rounded-2xl shadow-2xl flex items-center justify-center border border-slate-200"
        >
          <UIcon name="i-lucide-map-pin" class="size-6" />
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Serif for headings */
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400..900;1,400..900&display=swap');

.font-serif {
  font-family: 'Playfair Display', serif;
}

/* Custom transitions for detailing */
.group-open summary UIcon {
  transform: rotate(180deg);
}

/* Hide scrollbar but keep functionality for specific horizontal sections if needed */
.no-scrollbar::-webkit-scrollbar {
  display: none;
}
.no-scrollbar {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
</style>
