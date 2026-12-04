<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

// Embedded business data verbatim for used fields
const business = {
  title: "Jugnu's Salon I8 Markaz",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "First Floor, Jugnu's Salon I8 Markaz, Interlace Rd, I-8 Markaz I 8 Markaz I-8, Islamabad, 44790, Pakistan",
  complete_address: {
    street: "First Floor, Interlace Rd",
    borough: "I-8 Markaz I 8 Markaz I-8",
    city: "Islamabad",
    postal_code: "44790",
    state: "",
    country: "PK"
  },
  latitude: 33.6671886,
  longitude: 73.0766367,
  phone: "+92 305 5959954",
  review_count: 1315,
  review_rating: 4.8,
  reviews_per_rating: {
    "1": 53,
    "2": 5,
    "3": 14,
    "4": 57,
    "5": 1186
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcDj3b9zGYQCdk2I-1GyHcrMAWVkPlTi8syjbN3ldYqJrgYYTg9ZuWtSjD6ccj-8mhQTbO1OIiTrltbWprH3BLQWWS_5LnGfldpkl4ZzuqO4enyjTe3I4FLuSGSsqu6NQcHBq0DDrjji-lP=w1200-k-no",
  timezone: "Asia/Karachi",
  link: "https://www.google.com/maps/place/Jugnu%27s+Salon+I8+Markaz/data=!4m7!3m6!1s0x38dfed053adb53f1:0xa0599c63f5274581!8m2!3d33.6671886!4d73.0766367!16s%2Fg%2F11d_2fhcsc!19sChIJ8VPbOgXt3zgRgUUn9WOcWaA?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  place_id: "ChIJ8VPbOgXt3zgRgUUn9WOcWaA",
  open_hours: {
    Friday: ["10:30 AM–8:30 PM"],
    Monday: ["10:30 AM–8:30 PM"],
    Saturday: ["10:30 AM–8:30 PM"],
    Sunday: ["10:30 AM–8:30 PM"],
    Thursday: ["10:30 AM–8:30 PM"],
    Tuesday: ["10:30 AM–8:30 PM"],
    Wednesday: ["10:30 AM–8:30 PM"]
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible restroom", enabled: true },
        { name: "Wheelchair accessible entrance", enabled: false }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Muhammad Safyan",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUwjkx44ysnEWpSc15DIxKysGyp_9RdVPehKMxsIaEx0HWGpfk=s120-c-rp-mo-br100",
      Rating: 1,
      Description: "Extremely disappointing experience — not worth the money.\n\nI booked “Signature Makeup” for the bride, but the result was extremely poor. The makeup artist,”Sunny” did not contour properly, the eyebrows were excessively heavy, and the makeup did not suit or complement the bride’s face structure. She was naturally very pretty, but her features were not enhanced at all. It was a wise decision to only take the makeup service from them.\n\nWe were told she would be ready in 2 hours, but even after 4–4.5 hours, she was still not properly ready. The hairstyle had been discussed and selected in advance, yet they used hair extensions, charged extra for them, and did not do the requested hairstyle. When we questioned this, he said that he had 14–15 years of experience and knew better.\n\nHe also appeared more focused on the model’s photoshoot than on the bride, despite our appointment being booked 5-6 days in advance. Even after 4.5 hours, the bride’s nails were still not done on our big day, although she already had long nails, they only needed to apply simple nail polish.\n\nVery poor time management, unprofessional service, and disappointing makeup quality. We paid 50k for Signature Makeup and expected much better. Definitely not worth the price.",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfUpE08M1N0t6fBsyGITFhbtv76PlsezEJNqr-fN8CNafoIN4aLWeIk5nHFYJtTPr-5IClHUqKqaaLPFzEKWzJJ4WdGTCM3mE6C_IXVO_I4CIodeXTJnQmkgqj3BeW71NCr0yymR0EcNrI=k-no"
      ],
      published_at: "2026-09-25T05:59:12.888943Z"
    },
    {
      Name: "Maryam Akhtar",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocL4zZ3QgXtQMk5pKoxF1Rs9WdjSIgS_kji0ijBsWDCWHNx5dQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "got my hair dyed and highlights for the very first time by Mr. Rashid. He was exceptionally talented and very good at consultation regarding which shades to get. He spent 4 hours on my hair to get the perfect shade. He did everything from hair cut to the highlights.",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLcWFtjZ0nEM6dKk5otSn6nKENTht-gUYezwXe_J8C0o0Ya_FRsVWq-cD8PjrMurfofctRD64jlZD00IqZT0thBE5Vk4mhq--uIEObpYQzVP6UJKhoF5z1Z4hUiPgh_wnsgx5J9nyObnOvk=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLejQdVqi9xHiAxABwOIw2KvU_1yJ4nOg-UiRHTqDqeGCEbSBxjxtULcbxP6UblWmv-HrNWZmPw2K6TqaVK2njn9RoteiWMHgn02sTdbVVWMK9DkAzm5BCCFwnHhwSfRn5pCjGcIOUBG9kTA=k-no"
      ],
      published_at: "2026-09-12T16:46:52.694816Z"
    },
    {
      Name: "Komal Qaiser",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVKg6Oo72F2yKs06MLeB_5UwBD8HjYZ-fqru9vNcWQugk-kdUA=s120-c-rp-mo-ba12-br100",
      Rating: 1,
      Description: "Extremely disappointing experience — PKR 50,000 wasted.\n\nAs the bride, I booked their “Signature Bridal Makeup” and was extremely disappointed. Sunny’s makeup was poorly executed—no proper contouring, excessively heavy eyebrows, and the overall look did not suit my face structure or enhance my features.\n\nI was promised to be ready within 2 hours, but even after 4–4.5 hours, I was still not properly ready. My pre-discussed hairstyle was ignored, hair extensions were added and charged separately, and I was told that he “knew better” because of his 14–15 years of experience.\n\nDespite booking 5–6 days in advance, Sunny seemed more focused on the model’s photoshoot than the bride. Even my simple nail polish was left undone on my wedding day. They tried to spoil my big day..\n\nVery poor professionalism, terrible time management, and disappointing makeup. PKR 50,000 for Signature Makeup was absolutely not justified. Extremely regrettable experience.",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLc4yOEHXEB0VEo7fl0VM9TzKNy5i1BbTi6I08uTCP412rTajhM95ssoDNbiiZ4bz4M1Rtq-JxsuWSw3TLPhxIX8MtabSXbhkv5TFK9IrCGtfEFZUO4ECr18mO8QZ--OnA-SHQyaD7Z0kFOE=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLeHT0q07Cz2raK_A60Ytm2PyRR8MV-utYawJu8LHN9YYZaY9tDlIWKxfFkvS-ud7Kf3O2Az2BfbU0IqFfLiwbh0EU97NwrMH1cL1-nn3KGWE9UZCc_279KULj3OJ87xZZtjvWbfg1GphlfY=k-no"
      ],
      published_at: "2026-09-25T06:12:07.069898Z"
    },
    {
      Name: "T A. K",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjU_w2kLUMwvsm2enBWxZWAIQuHmPH3MyyXtleIlHTttuBP90-dYAA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Sunaina did such an amazing job with my blow dry! 💕 She gave my hair a beautiful, lively, bouncy look with so much volume. I absolutely loved how fresh and gorgeous my hair looked. She’s truly talented and knows exactly how to make your hair look its best. Highly recommend her! ✨",
      Images: null,
      published_at: "2026-11-21T09:15:17.209071Z"
    },
    {
      Name: "usman kiani",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWFoGlaSwC2AmNa5gM8c4KC25SXRT-bzncZtxh8sRmHzU1ffoy7=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I honestly couldn’t have asked for a better experience! Sunny did my makeup and styling for both my Barat and Walima, and she made me feel absolutely beautiful on both of my special days. Her work was beyond amazing, and I was extremely satisfied with both looks.\nShe is truly talented, professional, and so dedicated to her work. Everything was done with such perfection, elegance, and attention to detail. She understood exactly what I wanted and made sure I felt confident and gorgeous.\nThank you, Sunny, for making my bridal days even more special and memorable. I received so many compliments, and I couldn’t be happier with my decision to choose you. I would wholeheartedly recommend Sunny to every bride who wants to look and feel her absolute best on her big day. You truly deserve all the love and appreciation! ❤️✨\nA heartfelt review for your bridal makeup artist.",
      Images: null,
      published_at: "2026-11-26T04:56:59.186793Z"
    }
  ]
}

// Brand Style variables
const brandStyle = {
  '--brand': '#be185d',
  '--brand-dark': '#9d174d',
  '--brand-soft': '#fdf2f8',
  '--brand-ink': '#831843'
}

// Derived SEO and Head Meta
const pageTitle = `${business.title} | ${business.category} in Islamabad`
const pageDescription = `${business.title} is a ${business.category} in I-8 Markaz, Islamabad with a ${business.review_rating}-star rating from ${business.review_count} Google reviews.`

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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Image calls
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    category: business.category,
    telephone: business.phone,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      addressRegion: business.complete_address.state,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])

// Computed Data Helpers
const formattedPhoneLink = computed(() => {
  return `tel:${business.phone.replace(/[^\d+]/g, '')}`
})

const directionsUrl = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`
})

const embeddedMapUrl = computed(() => {
  return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
})

const formattedAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    'I-8 Markaz',
    business.complete_address.city,
    business.complete_address.postal_code,
    'Pakistan'
  ].filter(Boolean)
  return parts.join(', ')
})

const enabledAttributes = computed(() => {
  const list: string[] = []
  for (const group of business.about || []) {
    for (const opt of group.options || []) {
      if (opt.enabled) {
        list.push(opt.name)
      }
    }
  }
  return list
})

// Client Reviewed Offerings (Tier 2 Attributed)
const reviewedServices = [
  {
    title: 'Hair Dye & Highlights',
    description: 'Custom hair coloring, shade consultations, cuts, and full highlight treatments reviewed by clients.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Blow Dry & Styling',
    description: 'Volume-enhancing blow dry treatments and specialized hair styling sessions.',
    icon: 'i-lucide-scissors'
  },
  {
    title: 'Bridal & Event Makeup',
    description: 'Signature bridal makeup and hair styling for wedding functions including Barat and Walima ceremonies.',
    icon: 'i-lucide-heart'
  }
]

// Deduplicated Gallery Images from Reviews and Thumbnail
const galleryImages = computed(() => {
  const items: { url: string; alt: string; source: string }[] = []
  if (business.thumbnail) {
    items.push({
      url: business.thumbnail,
      alt: `${business.title} – Salon exterior and main entryway`,
      source: 'Main photo'
    })
  }

  for (const rev of business.user_reviews) {
    if (rev.Images && rev.Images.length > 0) {
      for (const imgUrl of rev.Images) {
        if (!items.some(i => i.url === imgUrl)) {
          items.push({
            url: imgUrl,
            alt: `Photo shared by ${rev.Name} in a Google review`,
            source: `Guest photo by ${rev.Name}`
          })
        }
      }
    }
  }
  return items.slice(0, 9)
})

// Rating Distribution Data
const ratingDistribution = computed(() => {
  const total = business.review_count || 1
  return [
    { stars: 5, count: business.reviews_per_rating['5'] || 0, percent: Math.round(((business.reviews_per_rating['5'] || 0) / total) * 100) },
    { stars: 4, count: business.reviews_per_rating['4'] || 0, percent: Math.round(((business.reviews_per_rating['4'] || 0) / total) * 100) },
    { stars: 3, count: business.reviews_per_rating['3'] || 0, percent: Math.round(((business.reviews_per_rating['3'] || 0) / total) * 100) },
    { stars: 2, count: business.reviews_per_rating['2'] || 0, percent: Math.round(((business.reviews_per_rating['2'] || 0) / total) * 100) },
    { stars: 1, count: business.reviews_per_rating['1'] || 0, percent: Math.round(((business.reviews_per_rating['1'] || 0) / total) * 100) }
  ]
})

// Hours Table Ordered Monday -> Sunday
const orderedDays = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const hoursList = computed(() => {
  return orderedDays.map(day => {
    const ranges = business.open_hours[day as keyof typeof business.open_hours]
    return {
      day,
      timeText: ranges && ranges.length > 0 ? ranges.join(', ') : 'Closed'
    }
  })
})

// Client Side Mounted State for Hydration Safety
const todayDayName = ref<string | null>(null)
const mobileMenuOpen = ref(false)
const expandedReviews = ref<Record<number, boolean>>({})

function toggleReview(index: number) {
  expandedReviews.value[index] = !expandedReviews.value[index]
}

function closeMobileMenu() {
  mobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && mobileMenuOpen.value) {
    closeMobileMenu()
  }
}

function handleImageError(event: Event) {
  const target = event.target as HTMLImageElement
  if (target && target.parentElement) {
    target.parentElement.style.display = 'none'
  }
}

function formatDate(isoStr: string) {
  try {
    const d = new Date(isoStr)
    return d.toLocaleDateString('en-US', { month: 'short', year: 'numeric' })
  } catch {
    return ''
  }
}

function getInitials(name: string) {
  return name
    .split(' ')
    .map(n => n[0])
    .filter(Boolean)
    .slice(0, 2)
    .join('')
    .toUpperCase()
}

onMounted(() => {
  try {
    const d = new Date()
    const formatter = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone || 'Asia/Karachi'
    })
    todayDayName.value = formatter.format(d)
  } catch {
    todayDayName.value = null
  }

  window.addEventListener('keydown', handleKeydown)
})
</script>

<template>
  <div :style="brandStyle" class="min-h-dvh bg-stone-50 text-stone-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <!-- Skip to main content -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand-ink) focus:ring-2 focus:ring-(--brand) focus:rounded-sm focus:shadow-md"
    >
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-stone-200">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between">
        <a href="#hero" class="flex flex-col focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">
          <span class="text-xl font-serif font-bold tracking-tight text-stone-900">{{ business.title }}</span>
          <span class="text-xs text-stone-500 font-medium tracking-wide uppercase">I-8 Markaz, Islamabad</span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center space-x-8 text-sm font-medium text-stone-700">
          <a href="#about" class="hover:text-(--brand) transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">Services</a>
          <a href="#gallery" class="hover:text-(--brand) transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">Location</a>
        </nav>

        <!-- Header Call CTA -->
        <div class="hidden md:flex items-center space-x-3">
          <a
            :href="formattedPhoneLink"
            class="inline-flex items-center justify-center min-h-[44px] px-5 py-2.5 rounded-sm text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2"
          >
            <UIcon name="i-lucide-phone" class="size-4 mr-2" aria-hidden="true" />
            <span>Call {{ business.phone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden inline-flex items-center justify-center p-2.5 rounded-sm text-stone-700 hover:bg-stone-100 min-h-[44px] min-w-[44px] focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div
        id="mobile-menu"
        v-aria-expanded="mobileMenuOpen"
        class="md:hidden border-b border-stone-200 bg-white px-4 pt-3 pb-6 space-y-3"
        :class="mobileMenuOpen ? 'block' : 'hidden'"
      >
        <nav class="flex flex-col space-y-2 text-base font-medium text-stone-800">
          <a href="#about" class="py-2 hover:text-(--brand) transition-colors" @click="closeMobileMenu">About</a>
          <a href="#services" class="py-2 hover:text-(--brand) transition-colors" @click="closeMobileMenu">Services</a>
          <a href="#gallery" class="py-2 hover:text-(--brand) transition-colors" @click="closeMobileMenu">Gallery</a>
          <a href="#reviews" class="py-2 hover:text-(--brand) transition-colors" @click="closeMobileMenu">Reviews</a>
          <a href="#hours" class="py-2 hover:text-(--brand) transition-colors" @click="closeMobileMenu">Hours</a>
          <a href="#location" class="py-2 hover:text-(--brand) transition-colors" @click="closeMobileMenu">Location</a>
        </nav>
        <div class="pt-2">
          <a
            :href="formattedPhoneLink"
            class="w-full inline-flex items-center justify-center min-h-[44px] px-5 py-3 rounded-sm text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-4 mr-2" aria-hidden="true" />
            <span>Call {{ business.phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section id="hero" class="scroll-mt-24 bg-white border-b border-stone-200 py-12 md:py-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
            <!-- Hero Text Content -->
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-sparkles" class="size-3.5" aria-hidden="true" />
                <span>{{ business.category }} in I-8 Markaz</span>
              </div>

              <h1 class="text-3xl sm:text-4xl md:text-5xl font-serif font-bold text-stone-900 tracking-tight leading-tight text-balance">
                {{ business.title }}
              </h1>

              <p class="text-base sm:text-lg text-stone-600 leading-relaxed max-w-2xl text-pretty">
                Serving clients in Islamabad with client-reviewed hair coloring, blow drying, highlights, and bridal styling services. Located on Interlace Road, I-8 Markaz.
              </p>

              <!-- Social Proof Badge -->
              <div class="flex items-center space-x-3 pt-1">
                <div class="flex items-center text-amber-500">
                  <UIcon name="i-lucide-star" class="size-5 fill-current" aria-hidden="true" />
                  <span class="ml-1.5 text-lg font-bold text-stone-900">{{ business.review_rating }}</span>
                </div>
                <span class="text-stone-300">|</span>
                <span class="text-sm font-medium text-stone-600">{{ business.review_count.toLocaleString() }} Google Reviews</span>
              </div>

              <!-- CTA Button Group -->
              <div class="pt-2 flex flex-col sm:flex-row items-stretch sm:items-center gap-3">
                <a
                  :href="formattedPhoneLink"
                  class="inline-flex items-center justify-center min-h-[48px] px-6 py-3 rounded-sm text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 shadow-xs"
                >
                  <UIcon name="i-lucide-phone" class="size-5 mr-2" aria-hidden="true" />
                  <span>Call {{ business.phone }}</span>
                </a>

                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center min-h-[48px] px-6 py-3 rounded-sm text-base font-semibold text-stone-800 bg-stone-100 hover:bg-stone-200 border border-stone-300 transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-stone-500 focus-visible:ring-offset-2"
                >
                  <UIcon name="i-lucide-map-pin" class="size-5 mr-2 text-stone-600" aria-hidden="true" />
                  <span>Get Directions</span>
                </a>
              </div>
            </div>

            <!-- Hero Image Frame -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-sm overflow-hidden bg-stone-100 border border-stone-200 shadow-sm aspect-4/3 sm:aspect-1/1">
                <img
                  :src="business.thumbnail"
                  :alt="`${business.title} – ${business.category}`"
                  width="1200"
                  height="1200"
                  loading="eager"
                  fetchpriority="high"
                  decoding="async"
                  class="w-full h-full object-cover"
                  @error="handleImageError"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section aria-label="Key salon details" class="bg-stone-100 border-b border-stone-200 py-4">
        <div class="max-w-6xl mx-auto px-4 sm:px-6">
          <div class="flex flex-wrap items-center justify-between gap-4 text-xs sm:text-sm text-stone-700 font-medium">
            <div class="flex items-center space-x-2">
              <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-current" aria-hidden="true" />
              <span><strong>{{ business.review_rating }} / 5.0</strong> ({{ business.review_count }} ratings)</span>
            </div>

            <div class="flex items-center space-x-2">
              <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand-ink)" aria-hidden="true" />
              <span>I-8 Markaz, Islamabad</span>
            </div>

            <div v-if="todayDayName" class="flex items-center space-x-2">
              <UIcon name="i-lucide-clock" class="size-4 text-stone-500" aria-hidden="true" />
              <span>Today ({{ todayDayName }}): <strong>10:30 AM–8:30 PM</strong></span>
            </div>

            <div v-if="enabledAttributes.length > 0" class="flex items-center space-x-2">
              <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-600" aria-hidden="true" />
              <span>{{ enabledAttributes.join(' · ') }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-16 md:py-24 bg-white border-b border-stone-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6">
          <div class="grid grid-cols-1 md:grid-cols-12 gap-12 items-center">
            <div class="md:col-span-7 space-y-6">
              <div class="space-y-2">
                <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">About the Salon</span>
                <h2 class="text-2xl sm:text-3xl font-serif font-bold text-stone-900 tracking-tight">
                  Beauty Salon Services in the Heart of I-8 Markaz
                </h2>
              </div>

              <p class="text-stone-700 leading-relaxed">
                Situated on the First Floor on Interlace Road in I-8 Markaz, Islamabad, {{ business.title }} offers salon and styling services. Clients visit for specialized hair coloring, highlight treatments, professional blow dry styling, and bridal makeup services.
              </p>

              <p class="text-stone-700 leading-relaxed">
                With a {{ business.review_rating }}-star average rating across over 1,300 Google reviews, visitors highlight personal consultations, shade selection guidance, and dedicated styling work.
              </p>

              <!-- Amenities / Accessibility list -->
              <div v-if="enabledAttributes.length > 0" class="pt-4 border-t border-stone-200">
                <h3 class="text-sm font-semibold text-stone-900 uppercase tracking-wider mb-3">Facility Amenities</h3>
                <ul class="space-y-2">
                  <li v-for="attr in enabledAttributes" :key="attr" class="flex items-center text-sm text-stone-700">
                    <UIcon name="i-lucide-check" class="size-4 text-emerald-600 mr-2 shrink-0" aria-hidden="true" />
                    <span>{{ attr }}</span>
                  </li>
                </ul>
              </div>
            </div>

            <!-- Key Info Card -->
            <div class="md:col-span-5 bg-stone-50 border border-stone-200 rounded-sm p-6 sm:p-8 space-y-6">
              <h3 class="text-lg font-serif font-bold text-stone-900 border-b border-stone-200 pb-3">Salon Information</h3>

              <div class="space-y-4 text-sm">
                <div class="flex items-start">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) mr-3 mt-0.5 shrink-0" aria-hidden="true" />
                  <div>
                    <span class="font-semibold block text-stone-900">Address</span>
                    <span class="text-stone-600 block mt-0.5">{{ formattedAddress }}</span>
                  </div>
                </div>

                <div class="flex items-start">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) mr-3 mt-0.5 shrink-0" aria-hidden="true" />
                  <div>
                    <span class="font-semibold block text-stone-900">Phone Contact</span>
                    <a :href="formattedPhoneLink" class="text-(--brand-ink) hover:underline font-medium block mt-0.5">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start">
                  <UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink) mr-3 mt-0.5 shrink-0" aria-hidden="true" />
                  <div>
                    <span class="font-semibold block text-stone-900">Weekly Schedule</span>
                    <span class="text-stone-600 block mt-0.5">Open Daily: 10:30 AM – 8:30 PM</span>
                  </div>
                </div>
              </div>

              <div class="pt-2">
                <a
                  :href="formattedPhoneLink"
                  class="w-full inline-flex items-center justify-center min-h-[44px] px-4 py-2.5 rounded-sm text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors"
                >
                  <UIcon name="i-lucide-phone" class="size-4 mr-2" aria-hidden="true" />
                  <span>Call for Inquiries</span>
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section (Attributed from Reviews) -->
      <section id="services" class="scroll-mt-24 py-16 md:py-24 bg-stone-50 border-b border-stone-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 space-y-12">
          <div class="text-center max-w-2xl mx-auto space-y-3">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Reviewed Services</span>
            <h2 class="text-2xl sm:text-3xl font-serif font-bold text-stone-900 tracking-tight">
              Hair Care & Styling Treatments
            </h2>
            <p class="text-sm sm:text-base text-stone-600 text-pretty">
              Services highlighted and reviewed by clients visiting {{ business.title }} in Islamabad.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            <div
              v-for="service in reviewedServices"
              :key="service.title"
              class="bg-white p-6 sm:p-8 rounded-sm border border-stone-200 shadow-xs space-y-4 hover:border-stone-300 transition-colors"
            >
              <div class="size-12 rounded-sm bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon :name="service.icon" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="text-lg font-serif font-bold text-stone-900">{{ service.title }}</h3>
              <p class="text-sm text-stone-600 leading-relaxed">{{ service.description }}</p>
            </div>
          </div>

          <div class="bg-white p-6 rounded-sm border border-stone-200 text-center max-w-xl mx-auto space-y-3">
            <p class="text-xs text-stone-500 font-medium">To inquire about appointment availability or specific service consultations:</p>
            <a
              :href="formattedPhoneLink"
              class="inline-flex items-center justify-center min-h-[44px] px-6 py-2.5 rounded-sm text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors"
            >
              <UIcon name="i-lucide-phone" class="size-4 mr-2" aria-hidden="true" />
              <span>Call {{ business.phone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length > 0" id="gallery" class="scroll-mt-24 py-16 md:py-24 bg-white border-b border-stone-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 space-y-10">
          <div class="text-center max-w-2xl mx-auto space-y-2">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Photo Gallery</span>
            <h2 class="text-2xl sm:text-3xl font-serif font-bold text-stone-900 tracking-tight">
              Photos Shared by Guests on Google
            </h2>
            <p class="text-sm text-stone-600">
              Real images shared by visitors and listed on Google Maps for {{ business.title }}.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(img, idx) in galleryImages"
              :key="idx"
              class="group relative aspect-4/3 bg-stone-100 rounded-sm overflow-hidden border border-stone-200 shadow-xs"
            >
              <img
                :src="img.url"
                :alt="img.alt"
                width="800"
                height="600"
                loading="lazy"
                decoding="async"
                class="w-full h-full object-cover transition-transform duration-300 group-hover:scale-105 motion-reduce:transform-none"
                @error="handleImageError"
              />
              <div class="absolute inset-x-0 bottom-0 bg-stone-900/70 backdrop-blur-xs p-3 text-white text-xs opacity-90">
                <span>{{ img.source }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section class="py-16 md:py-20 bg-stone-50 border-b border-stone-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 space-y-12">
          <div class="text-center max-w-2xl mx-auto space-y-2">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Client Feedback</span>
            <h2 class="text-2xl sm:text-3xl font-serif font-bold text-stone-900">
              Why Clients Visit Us in I-8 Markaz
            </h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-6 rounded-sm border border-stone-200 space-y-3">
              <div class="flex items-center space-x-1 text-amber-500">
                <UIcon name="i-lucide-star" class="size-4 fill-current" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-4 fill-current" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-4 fill-current" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-4 fill-current" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-4 fill-current" aria-hidden="true" />
              </div>
              <h3 class="text-base font-serif font-bold text-stone-900">High Review Volume</h3>
              <p class="text-sm text-stone-600 leading-relaxed">
                Over 1,300 Google reviews from clients seeking hair treatments, blow dry styling, and bridal makeup services.
              </p>
              <p class="text-xs italic text-stone-500 border-t border-stone-100 pt-3">
                “{{ business.review_rating }} out of 5 stars based on 1,315 verified rating entries.”
              </p>
            </div>

            <div class="bg-white p-6 rounded-sm border border-stone-200 space-y-3">
              <div class="flex items-center space-x-1 text-amber-500">
                <UIcon name="i-lucide-star" class="size-4 fill-current" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-4 fill-current" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-4 fill-current" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-4 fill-current" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-4 fill-current" aria-hidden="true" />
              </div>
              <h3 class="text-base font-serif font-bold text-stone-900">Hair Consultation & Coloring</h3>
              <p class="text-sm text-stone-600 leading-relaxed">
                Reviewers describe detailed color consultations for custom hair shades, cuts, and highlight applications.
              </p>
              <p class="text-xs italic text-stone-500 border-t border-stone-100 pt-3">
                “He was exceptionally talented and very good at consultation regarding which shades to get.” — Maryam A.
              </p>
            </div>

            <div class="bg-white p-6 rounded-sm border border-stone-200 space-y-3">
              <div class="flex items-center space-x-1 text-amber-500">
                <UIcon name="i-lucide-star" class="size-4 fill-current" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-4 fill-current" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-4 fill-current" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-4 fill-current" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-4 fill-current" aria-hidden="true" />
              </div>
              <h3 class="text-base font-serif font-bold text-stone-900">Voluminous Styling</h3>
              <p class="text-sm text-stone-600 leading-relaxed">
                Clients highlight blow dry sessions that produce fresh, bouncy, and lively volume for special occasions.
              </p>
              <p class="text-xs italic text-stone-500 border-t border-stone-100 pt-3">
                “She gave my hair a beautiful, lively, bouncy look with so much volume.” — T A. K.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-16 md:py-24 bg-white border-b border-stone-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 space-y-12">
          <div class="text-center max-w-2xl mx-auto space-y-2">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Google Reviews</span>
            <h2 class="text-2xl sm:text-3xl font-serif font-bold text-stone-900 tracking-tight">
              Selected Reviews from Visitors
            </h2>
            <p class="text-sm text-stone-600">
              Reflecting authentic client feedback published on Google for {{ business.title }}.
            </p>
          </div>

          <!-- Rating Overview & Breakdown -->
          <div class="grid grid-cols-1 md:grid-cols-12 gap-8 items-center bg-stone-50 p-6 sm:p-8 rounded-sm border border-stone-200">
            <div class="md:col-span-5 text-center md:text-left space-y-3 border-b md:border-b-0 md:border-r border-stone-200 pb-6 md:pb-0 md:pr-8">
              <div class="text-4xl sm:text-5xl font-serif font-bold text-stone-900">{{ business.review_rating }}</div>
              <div class="flex items-center justify-center md:justify-start space-x-1 text-amber-500">
                <UIcon name="i-lucide-star" class="size-5 fill-current" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-5 fill-current" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-5 fill-current" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-5 fill-current" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-5 fill-current" aria-hidden="true" />
              </div>
              <p class="text-sm text-stone-600">Overall rating based on {{ business.review_count.toLocaleString() }} total reviews on Google</p>
              <div class="pt-2">
                <a
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center text-xs font-semibold text-(--brand-ink) hover:underline"
                >
                  <span>View Google Maps Listing</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5 ml-1" aria-hidden="true" />
                </a>
              </div>
            </div>

            <!-- Distribution Bar Chart -->
            <div class="md:col-span-7 space-y-2">
              <div v-for="item in ratingDistribution" :key="item.stars" class="flex items-center text-xs sm:text-sm">
                <span class="w-12 text-stone-700 font-medium flex items-center">
                  {{ item.stars }} <UIcon name="i-lucide-star" class="size-3 text-amber-500 fill-current ml-1" aria-hidden="true" />
                </span>
                <div class="flex-1 mx-3 h-3 bg-stone-200 rounded-full overflow-hidden">
                  <div class="h-full bg-amber-400 rounded-full" :style="{ width: `${item.percent}%` }"></div>
                </div>
                <span class="w-16 text-right text-stone-500 font-mono">{{ item.count }}</span>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div
              v-for="(rev, idx) in business.user_reviews"
              :key="idx"
              class="bg-stone-50 border border-stone-200 rounded-sm p-6 flex flex-col justify-between space-y-4 shadow-xs"
            >
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center space-x-3">
                    <img
                      v-if="rev.ProfilePicture"
                      :src="rev.ProfilePicture"
                      :alt="rev.Name"
                      width="40"
                      height="40"
                      loading="lazy"
                      decoding="async"
                      class="size-10 rounded-full object-cover border border-stone-200"
                      @error="handleImageError"
                    />
                    <div v-else class="size-10 rounded-full bg-stone-300 text-stone-700 font-bold flex items-center justify-center text-sm">
                      {{ getInitials(rev.Name) }}
                    </div>
                    <div>
                      <span class="font-semibold text-stone-900 text-sm block">{{ rev.Name }}</span>
                      <span class="text-xs text-stone-500 block" v-if="rev.published_at">{{ formatDate(rev.published_at) }}</span>
                    </div>
                  </div>

                  <div class="flex items-center text-amber-500">
                    <UIcon
                      v-for="s in 5"
                      :key="s"
                      name="i-lucide-star"
                      class="size-4"
                      :class="s <= rev.Rating ? 'fill-current text-amber-500' : 'text-stone-300'"
                      aria-hidden="true"
                    />
                  </div>
                </div>

                <p
                  class="text-xs sm:text-sm text-stone-700 leading-relaxed whitespace-pre-line"
                  :class="{ 'line-clamp-4': !expandedReviews[idx] }"
                >
                  {{ rev.Description }}
                </p>

                <button
                  v-if="rev.Description && rev.Description.length > 200"
                  type="button"
                  class="text-xs font-semibold text-(--brand-ink) hover:underline focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs"
                  @click="toggleReview(idx)"
                >
                  {{ expandedReviews[idx] ? 'Show less' : 'Read full review' }}
                </button>
              </div>

              <!-- Review Images if present -->
              <div v-if="rev.Images && rev.Images.length > 0" class="flex gap-2 pt-2 border-t border-stone-200">
                <img
                  v-for="(rImg, rIdx) in rev.Images"
                  :key="rIdx"
                  :src="rImg"
                  :alt="`Photo uploaded by ${rev.Name}`"
                  width="100"
                  height="100"
                  loading="lazy"
                  decoding="async"
                  class="size-14 object-cover rounded-xs border border-stone-200"
                  @error="handleImageError"
                />
              </div>
            </div>
          </div>

          <div class="text-center pt-4">
            <a
              :href="business.link"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center justify-center min-h-[44px] px-6 py-2.5 rounded-sm text-sm font-semibold text-stone-800 bg-stone-100 hover:bg-stone-200 border border-stone-300 transition-colors"
            >
              <span>Read All {{ business.review_count.toLocaleString() }} Reviews on Google Maps</span>
              <UIcon name="i-lucide-arrow-right" class="size-4 ml-2" aria-hidden="true" />
            </a>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="scroll-mt-24 py-16 md:py-24 bg-stone-50 border-b border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 space-y-10">
          <div class="text-center max-w-xl mx-auto space-y-2">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Weekly Schedule</span>
            <h2 class="text-2xl sm:text-3xl font-serif font-bold text-stone-900 tracking-tight">
              Opening Hours
            </h2>
            <p class="text-sm text-stone-600">
              Regular operating hours for {{ business.title }} in I-8 Markaz.
            </p>
          </div>

          <div class="bg-white border border-stone-200 rounded-sm overflow-hidden shadow-xs">
            <div class="divide-y divide-stone-200">
              <div
                v-for="row in hoursList"
                :key="row.day"
                class="flex items-center justify-between p-4 sm:px-6 text-sm"
                :class="{ 'bg-(--brand-soft) font-semibold text-(--brand-ink)': todayDayName === row.day }"
              >
                <div class="flex items-center space-x-3">
                  <span class="w-28 font-medium text-stone-900" :class="{ 'text-(--brand-ink) font-bold': todayDayName === row.day }">
                    {{ row.day }}
                  </span>
                  <UBadge
                    v-if="todayDayName === row.day"
                    color="neutral"
                    variant="subtle"
                    size="xs"
                  >
                    Today
                  </UBadge>
                </div>
                <span class="text-stone-700 font-mono text-xs sm:text-sm">
                  {{ row.timeText }}
                </span>
              </div>
            </div>
          </div>

          <div class="text-center text-xs text-stone-500">
            <span>Operating in Asia/Karachi timezone. Call ahead for holiday or event timings.</span>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="scroll-mt-24 py-16 md:py-24 bg-white border-b border-stone-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 space-y-10">
          <div class="text-center max-w-2xl mx-auto space-y-2">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Location & Directions</span>
            <h2 class="text-2xl sm:text-3xl font-serif font-bold text-stone-900 tracking-tight">
              Visit Us in Islamabad
            </h2>
            <p class="text-sm text-stone-600">
              Located on Interlace Road, First Floor in I-8 Markaz.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            <!-- Address details -->
            <div class="lg:col-span-5 bg-stone-50 p-6 sm:p-8 border border-stone-200 rounded-sm space-y-6">
              <h3 class="text-lg font-serif font-bold text-stone-900 border-b border-stone-200 pb-3">Address & Directions</h3>

              <div class="space-y-4 text-sm text-stone-700">
                <div class="flex items-start">
                  <UIcon name="i-lucide-building" class="size-5 text-(--brand-ink) mr-3 mt-0.5 shrink-0" aria-hidden="true" />
                  <div>
                    <span class="font-semibold block text-stone-900">Building Location</span>
                    <span class="block mt-0.5">First Floor, Interlace Rd</span>
                  </div>
                </div>

                <div class="flex items-start">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) mr-3 mt-0.5 shrink-0" aria-hidden="true" />
                  <div>
                    <span class="font-semibold block text-stone-900">Borough & City</span>
                    <span class="block mt-0.5">I-8 Markaz, Islamabad, 44790, Pakistan</span>
                  </div>
                </div>

                <div class="flex items-start">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) mr-3 mt-0.5 shrink-0" aria-hidden="true" />
                  <div>
                    <span class="font-semibold block text-stone-900">Telephone</span>
                    <a :href="formattedPhoneLink" class="text-(--brand-ink) hover:underline font-medium block mt-0.5">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>
              </div>

              <div class="pt-2 flex flex-col gap-3">
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center min-h-[44px] px-5 py-3 rounded-sm text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors"
                >
                  <UIcon name="i-lucide-map-pin" class="size-4 mr-2" aria-hidden="true" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7 bg-stone-100 rounded-sm border border-stone-200 overflow-hidden h-[360px] sm:h-[420px] relative">
              <iframe
                :src="embeddedMapUrl"
                width="100%"
                height="100%"
                style="border:0;"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :title="`Map showing location of ${business.title}`"
                class="w-full h-full"
              ></iframe>
              <div class="absolute bottom-2 right-2 bg-white/90 backdrop-blur-xs px-3 py-1.5 rounded-xs border border-stone-200 text-xs shadow-xs">
                <a :href="business.link" target="_blank" rel="noopener noreferrer" class="text-stone-800 hover:text-(--brand-ink) font-medium">
                  Open in Google Maps
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Banner CTA Section -->
      <section id="contact" class="scroll-mt-24 py-16 md:py-20 bg-(--brand-soft) border-b border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 text-center space-y-6">
          <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Contact Us</span>
          <h2 class="text-2xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
            Connect with {{ business.title }}
          </h2>
          <p class="text-base text-stone-700 max-w-xl mx-auto text-pretty">
            For inquiries regarding hair styling, coloring consultations, or bridal makeup sessions in I-8 Markaz, call us directly.
          </p>

          <div class="pt-2 flex flex-col sm:flex-row items-center justify-center gap-4">
            <a
              :href="formattedPhoneLink"
              class="inline-flex items-center justify-center min-h-[48px] px-8 py-3.5 rounded-sm text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs"
            >
              <UIcon name="i-lucide-phone" class="size-5 mr-2" aria-hidden="true" />
              <span>Call {{ business.phone }}</span>
            </a>

            <a
              :href="directionsUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center justify-center min-h-[48px] px-8 py-3.5 rounded-sm text-base font-semibold text-stone-800 bg-white hover:bg-stone-50 border border-stone-300 transition-colors"
            >
              <UIcon name="i-lucide-map-pin" class="size-5 mr-2 text-stone-600" aria-hidden="true" />
              <span>Get Directions</span>
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-12 md:py-16 text-sm">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 space-y-10">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8 border-b border-stone-800 pb-10">
          <div class="md:col-span-5 space-y-3">
            <h3 class="text-lg font-serif font-bold text-white">{{ business.title }}</h3>
            <p class="text-stone-400 text-xs sm:text-sm max-w-sm">
              {{ business.category }} located in I-8 Markaz, Islamabad, Pakistan.
            </p>
            <div class="text-xs text-stone-500">
              <span>Google Rating: {{ business.review_rating }} ★ ({{ business.review_count }} reviews)</span>
            </div>
          </div>

          <div class="md:col-span-3 space-y-2">
            <h4 class="text-xs font-semibold text-stone-200 uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-1.5 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="md:col-span-4 space-y-2">
            <h4 class="text-xs font-semibold text-stone-200 uppercase tracking-wider">Address & Contact</h4>
            <p class="text-xs text-stone-400 leading-relaxed">
              First Floor, Interlace Rd, I-8 Markaz, Islamabad, 44790, Pakistan
            </p>
            <p class="text-xs text-stone-300 pt-1">
              Phone: <a :href="formattedPhoneLink" class="hover:underline text-white">{{ business.phone }}</a>
            </p>
            <p class="text-xs text-stone-400">
              Open Daily: 10:30 AM – 8:30 PM
            </p>
          </div>
        </div>

        <div class="flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <div class="flex space-x-4">
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="hover:text-stone-400 transition-colors">
              Google Maps Listing
            </a>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>
