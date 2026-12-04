<script setup lang="ts">
const business = {
  name: "Jugnu's Salon I8 Markaz",
  category: "Beauty salon",
  address: "First Floor, Interlace Rd, I-8 Markaz, Islamabad, 44790, Pakistan",
  phone: "+92 305 5959954",
  rating: 4.8,
  reviewCount: 1315,
  hours: {
    "Monday": "10:30 AM – 8:30 PM",
    "Tuesday": "10:30 AM – 8:30 PM",
    "Wednesday": "10:30 AM – 8:30 PM",
    "Thursday": "10:30 AM – 8:30 PM",
    "Friday": "10:30 AM – 8:30 PM",
    "Saturday": "10:30 AM – 8:30 PM",
    "Sunday": "10:30 AM – 8:30 PM"
  },
  reviews: [
    { name: "Maryam Akhtar", rating: 5, text: "Got my hair dyed and highlights for the very first time by Mr. Rashid. He was exceptionally talented and very good at consultation regarding which shades to get." },
    { name: "T A. K", rating: 5, text: "Sunaina did such an amazing job with my blow dry! She gave my hair a beautiful, lively, bouncy look with so much volume." },
    { name: "usman kiani", rating: 5, text: "I honestly couldn’t have asked for a better experience! Sunny did my makeup and styling for both my Barat and Walima, and she made me feel absolutely beautiful." }
  ]
}

useSeoMeta({
  title: `${business.name} | ${business.category} in Islamabad`,
  description: `Visit ${business.name} in I-8 Markaz, Islamabad for professional beauty salon services. Rated 4.8 stars by our satisfied clients. Book your appointment today.`,
  ogTitle: business.name,
  ogDescription: `Professional ${business.category} services in Islamabad. Experience premium beauty treatments at ${business.name}.`,
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})

defineOgImage('BusinessInfoSquare.takumi', {}, {
  key: 'whatsapp',
  width: 800,
  height: 800,
})

const isMenuOpen = ref(false)
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' },
]
</script>

<template>
  <UApp>
    <div class="min-h-screen bg-white text-gray-900">
      <!-- Header -->
      <header class="sticky top-0 z-50 border-b border-gray-100 bg-white/80 backdrop-blur-md">
        <div class="mx-auto flex max-w-7xl items-center justify-between px-6 py-4">
          <div class="text-xl font-bold tracking-tight text-pink-600">{{ business.name }}</div>
          
          <nav class="hidden md:flex items-center gap-8">
            <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium text-gray-600 hover:text-pink-600 transition-colors">
              {{ link.name }}
            </a>
            <UButton label="Book Appointment" color="pink" variant="solid" />
          </nav>

          <button class="md:hidden" @click="isMenuOpen = !isMenuOpen">
            <UIcon name="i-lucide-menu" class="text-2xl" />
          </button>
        </div>
      </header>

      <!-- Hero Section -->
      <section class="mx-auto max-w-7xl px-6 py-16 md:py-24 grid md:grid-cols-2 gap-12 items-center">
        <div>
          <div class="inline-flex items-center gap-2 rounded-full bg-pink-50 px-3 py-1 text-sm text-pink-700 mb-6">
            <UIcon name="i-lucide-star" class="text-yellow-500" />
            <span>{{ business.rating }} Rating ({{ business.reviewCount }}+ reviews)</span>
          </div>
          <h1 class="text-5xl md:text-6xl font-extrabold tracking-tight mb-6">Elevate Your Beauty at <span class="text-pink-600">Jugnu's Salon</span></h1>
          <p class="text-lg text-gray-600 mb-8 max-w-lg">From expert hair styling and coloring to signature bridal makeup, our talented artists provide premium beauty services in the heart of Islamabad.</p>
          <div class="flex gap-4">
            <UButton label="Book Now" size="xl" color="pink" />
            <UButton label="Call Us" variant="outline" color="gray" :to="`tel:${business.phone}`" />
          </div>
        </div>
        <div class="relative rounded-3xl overflow-hidden shadow-2xl">
          <img src="https://lh3.googleusercontent.com/grass-cs/AABkmLcDj3b9zGYQCdk2I-1GyHcrMAWVkPlTi8syjbN3ldYqJrgYYTg9ZuWtSjD6ccj-8mhQTbO1OIiTrltbWprH3BLQWWS_5LnGfldpkl4ZzuqO4enyjTe3I4FLuSGSsqu6NQcHBq0DDrjji-lP=w408-h501-k-no" alt="Salon Interior" class="w-full h-auto object-cover aspect-[4/3]" />
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="bg-gray-50 py-20">
        <div class="mx-auto max-w-7xl px-6 grid md:grid-cols-2 gap-16 items-center">
          <div>
            <h2 class="text-3xl font-bold mb-6">Professional Beauty Excellence</h2>
            <p class="text-gray-600 mb-4">Located in I-8 Markaz, Jugnu's Salon is your destination for premium salon services. Our team of experienced stylists and makeup artists is dedicated to enhancing your natural features and providing a relaxing, professional experience.</p>
            <p class="text-gray-600">Whether you're looking for a fresh haircut, vibrant highlights, or professional makeup for your special day, we are here to help you look and feel your best.</p>
          </div>
          <div class="grid grid-cols-2 gap-4">
            <div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100">
              <UIcon name="i-lucide-scissors" class="text-3xl text-pink-500 mb-4" />
              <h3 class="font-bold mb-1">Hair Styling</h3>
              <p class="text-sm text-gray-500">Expert cuts & blow-dries</p>
            </div>
            <div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100">
              <UIcon name="i-lucide-palette" class="text-3xl text-pink-500 mb-4" />
              <h3 class="font-bold mb-1">Coloring</h3>
              <p class="text-sm text-gray-500">Highlights & custom shades</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 mx-auto max-w-7xl px-6">
        <h2 class="text-3xl font-bold mb-12 text-center">What Our Clients Say</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="review in business.reviews" :key="review.name" class="p-8 rounded-2xl border border-gray-100 bg-white shadow-sm">
            <div class="flex gap-1 text-yellow-400 mb-4">
              <UIcon v-for="i in review.rating" :key="i" name="i-lucide-star" />
            </div>
            <p class="text-gray-600 mb-6 italic">"{{ review.text }}"</p>
            <p class="font-bold text-sm text-pink-600">— {{ review.name }}</p>
          </div>
        </div>
      </section>

      <!-- Contact & Footer -->
      <footer id="contact" class="bg-gray-900 text-gray-300 py-16">
        <div class="mx-auto max-w-7xl px-6 grid md:grid-cols-3 gap-12">
          <div>
            <h3 class="text-white font-bold text-lg mb-4">{{ business.name }}</h3>
            <p class="text-sm mb-4">{{ business.address }}</p>
            <a :href="`tel:${business.phone}`" class="block text-pink-400 hover:text-white transition-colors">{{ business.phone }}</a>
          </div>
          <div>
            <h3 class="text-white font-bold text-lg mb-4">Opening Hours</h3>
            <ul class="space-y-1 text-sm">
              <li v-for="(time, day) in business.hours" :key="day" class="flex justify-between">
                <span class="text-gray-400">{{ day }}</span>
                <span>{{ time }}</span>
              </li>
            </ul>
          </div>
          <div>
            <h3 class="text-white font-bold text-lg mb-4">Quick Links</h3>
            <div class="flex flex-col gap-2 text-sm">
              <a href="#" class="hover:text-white">Directions</a>
              <a href="#" class="hover:text-white">Book Appointment</a>
            </div>
          </div>
        </div>
        <div class="mx-auto max-w-7xl px-6 mt-12 pt-8 border-t border-gray-800 text-sm text-center">
          &copy; {{ new Date().getFullYear() }} {{ business.name }}. All rights reserved.
        </div>
      </footer>
    </div>
  </UApp>
</template>
