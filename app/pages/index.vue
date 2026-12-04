<script setup lang="ts">
import { ref } from 'vue'

const business = {
  title: "Jugnu's Salon I8 Markaz",
  category: "Beauty Salon",
  address: "First Floor, Interlace Rd, I-8 Markaz, Islamabad, 44790, Pakistan",
  phone: "+92 305 5959954",
  review_count: 1315,
  review_rating: 4.8,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcDj3b9zGYQCdk2I-1GyHcrMAWVkPlTi8syjbN3ldYqJrgYYTg9ZuWtSjD6ccj-8mhQTbO1OIiTrltbWprH3BLQWWS_5LnGfldpkl4ZzuqO4enyjTe3I4FLuSGSsqu6NQcHBq0DDrjji-lP=w408-h501-k-no",
  open_hours: {
    Monday: ["10:30 AM–8:30 PM"],
    Tuesday: ["10:30 AM–8:30 PM"],
    Wednesday: ["10:30 AM–8:30 PM"],
    Thursday: ["10:30 AM–8:30 PM"],
    Friday: ["10:30 AM–8:30 PM"],
    Saturday: ["10:30 AM–8:30 PM"],
    Sunday: ["10:30 AM–8:30 PM"]
  },
  services: [
    { name: "Signature Bridal & Party Makeup", desc: "Expert styling and makeup artistry tailored for your special occasions." },
    { name: "Hair Styling & Blow Dry", desc: "Voluminous, lively, and bouncy blow-drys by expert stylists." },
    { name: "Hair Coloring & Highlights", desc: "Customized shades, professional consultations, and precision application." },
    { name: "Nail Care & Polishing", desc: "Complete manicure and polish services to complete your look." }
  ],
  accessibility: [
    { name: "Wheelchair accessible restroom", enabled: true }
  ],
  user_reviews: [
    {
      Name: "Maryam Akhtar",
      Rating: 5,
      Description: "got my hair dyed and highlights for the very first time by Mr. Rashid. He was exceptionally talented and very good at consultation regarding which shades to get. He spent 4 hours on my hair to get the perfect shade. He did everything from hair cut to the highlights.",
      When: "2 months ago"
    },
    {
      Name: "T A. K",
      Rating: 5,
      Description: "Sunaina did such an amazing job with my blow dry! 💕 She gave my hair a beautiful, lively, bouncy look with so much volume. I absolutely loved how fresh and gorgeous my hair looked.",
      When: "a week ago"
    },
    {
      Name: "usman kiani",
      Rating: 5,
      Description: "I honestly couldn’t have asked for a better experience! Sunny did my makeup and styling for both my Barat and Walima, and she made me feel absolutely beautiful on both of my special days.",
      When: "a week ago"
    }
  ]
}

const mobileMenuOpen = ref(false)

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Visit ${business.title} in I-8 Markaz, Islamabad for expert hair styling, coloring, and professional beauty services. Rated 4.8 by over 1,300 clients.`,
  ogTitle: `${business.title} | ${business.category}`,
  ogDescription: `Professional beauty salon services in Islamabad. Book your appointment today.`
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans selection:bg-rose-100 selection:text-rose-900">
    <!-- Navigation -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2">
          <span class="text-xl font-semibold tracking-tight text-gray-900 font-serif">Jugnu's Salon</span>
          <span class="text-xs uppercase tracking-widest px-2 py-0.5 bg-rose-50 text-rose-700 font-medium rounded">I-8 Markaz</span>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-600">
          <a href="#about" class="hover:text-rose-600 transition-colors">About</a>
          <a href="#services" class="hover:text-rose-600 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-rose-600 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-rose-600 transition-colors">Hours</a>
          <a href="#contact" class="hover:text-rose-600 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${business.phone}`" class="inline-flex items-center justify-center px-5 py-2.5 rounded-full bg-rose-600 text-white text-sm font-medium hover:bg-rose-700 transition-all shadow-sm hover:shadow">
            Book Appointment
          </a>
        </div>

        <button @click="mobileMenuOpen = !mobileMenuOpen" class="md:hidden p-2 text-gray-600 hover:text-gray-900">
          <span class="sr-only">Open Menu</span>
          <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" class="md:hidden border-b border-gray-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="mobileMenuOpen = false" class="block py-2 text-gray-600 font-medium">About</a>
        <a href="#services" @click="mobileMenuOpen = false" class="block py-2 text-gray-600 font-medium">Services</a>
        <a href="#reviews" @click="mobileMenuOpen = false" class="block py-2 text-gray-600 font-medium">Reviews</a>
        <a href="#hours" @click="mobileMenuOpen = false" class="block py-2 text-gray-600 font-medium">Hours</a>
        <a href="#contact" @click="mobileMenuOpen = false" class="block py-2 text-gray-600 font-medium">Contact</a>
        <div class="pt-2">
          <a :href="`tel:${business.phone}`" class="block w-full text-center py-2.5 rounded-full bg-rose-600 text-white font-medium">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <!-- Hero Section -->
    <section class="relative overflow-hidden py-16 lg:py-24 bg-gradient-to-b from-rose-50/50 to-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
          <div class="lg:col-span-7 space-y-6">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-100/60 text-rose-800 text-xs font-semibold tracking-wide uppercase">
              <span>⭐ {{ business.review_rating }} / 5.0 Rating</span>
              <span class="text-rose-300">•</span>
              <span>{{ business.review_count }}+ Reviews</span>
            </div>
            
            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold text-gray-900 tracking-tight leading-tight">
              Elevate Your Natural Beauty in Islamabad
            </h1>
            
            <p class="text-lg text-gray-600 max-w-xl leading-relaxed">
              Welcome to <strong class="font-semibold text-gray-900">{{ business.title }}</strong>, your premier destination for professional hair styling, coloring, and signature beauty treatments located in the heart of I-8 Markaz.
            </p>

            <div class="flex flex-col sm:flex-row gap-4 pt-2">
              <a :href="`tel:${business.phone}`" class="inline-flex items-center justify-center px-8 py-3.5 rounded-full bg-gray-900 text-white font-medium hover:bg-gray-800 transition-all shadow-md">
                Call {{ business.phone }}
              </a>
              <a href="#services" class="inline-flex items-center justify-center px-8 py-3.5 rounded-full border border-gray-300 text-gray-700 font-medium hover:bg-gray-50 transition-all">
                Explore Services
              </a>
            </div>

            <div class="pt-6 border-t border-gray-200/60 flex items-center gap-6 text-sm text-gray-500">
              <div class="flex items-center gap-2">
                <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
                <span>Open Daily 10:30 AM - 8:30 PM</span>
              </div>
              <div>📍 I-8 Markaz, Islamabad</div>
            </div>
          </div>

          <div class="lg:col-span-5 relative">
            <div class="relative mx-auto max-w-md lg:max-w-none">
              <div class="absolute -inset-4 bg-rose-200/30 rounded-3xl -rotate-1 filter blur-sm"></div>
              <img 
                :src="business.thumbnail" 
                :alt="business.title"
                class="relative rounded-2xl shadow-xl w-full h-[450px] object-cover border border-gray-100"
              />
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Highlights Section -->
    <section class="py-12 border-y border-gray-100 bg-gray-50/50">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8 text-center">
          <div class="p-6 bg-white rounded-xl shadow-sm border border-gray-100">
            <div class="text-3xl font-serif font-bold text-gray-900 mb-1">4.8 / 5.0</div>
            <div class="text-sm font-medium text-gray-600">Overall Google Rating</div>
            <p class="text-xs text-gray-400 mt-1">Based on 1,315+ verified customer reviews</p>
          </div>
          <div class="p-6 bg-white rounded-xl shadow-sm border border-gray-100">
            <div class="text-3xl font-serif font-bold text-gray-900 mb-1">Expert Team</div>
            <div class="text-sm font-medium text-gray-600">Master Stylists & Artists</div>
            <p class="text-xs text-gray-400 mt-1">Specialized in bridal styling, cuts & color</p>
          </div>
          <div class="p-6 bg-white rounded-xl shadow-sm border border-gray-100">
            <div class="text-3xl font-serif font-bold text-gray-900 mb-1">Prime Location</div>
            <div class="text-sm font-medium text-gray-600">I-8 Markaz, Islamabad</div>
            <p class="text-xs text-gray-400 mt-1">Wheelchair accessible facilities available</p>
          </div>
        </div>
      </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
          <div class="lg:col-span-6 space-y-6">
            <h2 class="text-xs font-semibold uppercase tracking-widest text-rose-600">About Our Salon</h2>
            <h3 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900">
              Your Sanctuary for Beauty & Personal Care in Islamabad
            </h3>
            <p class="text-gray-600 leading-relaxed">
              Located on the first floor in I-8 Markaz, Jugnu's Salon provides high-end beauty treatments, bridal packages, and professional hair services. Our dedicated team of experts is committed to delivering exceptional care and precision styling tailored to your unique features.
            </p>
            <div class="space-y-3 pt-2">
              <div v-for="item in business.accessibility" :key="item.name" class="flex items-center gap-3 text-sm text-gray-700">
                <svg class="w-5 h-5 text-emerald-600 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                </svg>
                <span>{{ item.name }}</span>
              </div>
              <div class="flex items-center gap-3 text-sm text-gray-700">
                <svg class="w-5 h-5 text-emerald-600 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                </svg>
                <span>Professional consultations for hair and skin treatments</span>
              </div>
            </div>
          </div>
          <div class="lg:col-span-6">
            <div class="grid grid-cols-2 gap-4">
              <img :src="business.thumbnail" alt="Salon Interior" class="rounded-2xl shadow-md w-full h-64 object-cover" />
              <img :src="business.thumbnail" alt="Hair Styling" class="rounded-2xl shadow-md w-full h-64 object-cover mt-8" />
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Services Section -->
    <section id="services" class="py-20 bg-gray-50/50 border-y border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-2xl mx-auto mb-16">
          <h2 class="text-xs font-semibold uppercase tracking-widest text-rose-600 mb-2">Our Offerings</h2>
          <h3 class="text-3xl font-serif font-bold text-gray-900">Expert Beauty & Salon Services</h3>
          <p class="text-gray-600 mt-3">Discover our range of professional styling and treatment options designed to help you look and feel your absolute best.</p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
          <div v-for="service in business.services" :key="service.name" class="p-6 bg-white rounded-2xl shadow-sm border border-gray-100 hover:shadow-md transition-shadow flex flex-col justify-between">
            <div>
              <div class="w-10 h-10 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center mb-4 font-bold">✨</div>
              <h4 class="text-lg font-semibold text-gray-900 mb-2">{{ service.name }}</h4>
              <p class="text-sm text-gray-600 leading-relaxed">{{ service.desc }}</p>
            </div>
            <div class="mt-6 pt-4 border-t border-gray-100">
              <a :href="`tel:${business.phone}`" class="text-sm font-medium text-rose-600 hover:text-rose-700 inline-flex items-center gap-1">
                Book Service →
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Customer Reviews -->
    <section id="reviews" class="py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-2xl mx-auto mb-16">
          <h2 class="text-xs font-semibold uppercase tracking-widest text-rose-600 mb-2">Testimonials</h2>
          <h3 class="text-3xl font-serif font-bold text-gray-900">What Our Clients Say</h3>
          <p class="text-gray-600 mt-3">Read authentic reviews from clients who have experienced our services firsthand.</p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <div v-for="review in business.user_reviews" :key="review.Name" class="p-6 bg-white rounded-2xl shadow-sm border border-gray-100 flex flex-col justify-between">
            <div class="space-y-4">
              <div class="flex items-center gap-1 text-amber-400">
                <span v-for="n in review.Rating" :key="n">★</span>
              </div>
              <p class="text-gray-600 text-sm leading-relaxed italic">"{{ review.Description }}"</p>
            </div>
            <div class="mt-6 pt-4 border-t border-gray-100 flex items-center justify-between">
              <span class="font-semibold text-gray-900 text-sm">{{ review.Name }}</span>
              <span class="text-xs text-gray-400">{{ review.When }}</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Opening Hours & Location -->
    <section id="hours" class="py-20 bg-gray-50/50 border-y border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-12">
          <!-- Hours -->
          <div class="p-8 bg-white rounded-2xl shadow-sm border border-gray-100">
            <h3 class="text-2xl font-serif font-bold text-gray-900 mb-6">Operating Hours</h3>
            <div class="space-y-3">
              <div v-for="(hours, day) in business.open_hours" :key="day" class="flex justify-between py-2 border-b border-gray-100 text-sm">
                <span class="font-medium text-gray-700">{{ day }}</span>
                <span class="text-gray-600">{{ hours[0] }}</span>
              </div>
            </div>
          </div>

          <!-- Location & Contact -->
          <div id="contact" class="p-8 bg-white rounded-2xl shadow-sm border border-gray-100 flex flex-col justify-between">
            <div>
              <h3 class="text-2xl font-serif font-bold text-gray-900 mb-6">Visit & Contact</h3>
              <div class="space-y-4 text-sm text-gray-600">
                <p class="flex items-start gap-3">
                  <span class="font-semibold text-gray-900 shrink-0">Address:</span>
                  <span>{{ business.address }}</span>
                </p>
                <p class="flex items-center gap-3">
                  <span class="font-semibold text-gray-900 shrink-0">Phone:</span>
                  <a :href="`tel:${business.phone}`" class="text-rose-600 hover:underline font-medium">{{ business.phone }}</a>
                </p>
              </div>
            </div>
            <div class="mt-8 pt-6 border-t border-gray-100">
              <a :href="`tel:${business.phone}`" class="w-full inline-flex items-center justify-center px-6 py-3 rounded-full bg-rose-600 text-white font-medium hover:bg-rose-700 transition-all shadow-sm">
                Call Now to Book
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center justify-between gap-6">
        <div>
          <span class="text-lg font-serif font-semibold tracking-tight">{{ business.title }}</span>
          <p class="text-xs text-gray-400 mt-1">Professional Beauty Salon in I-8 Markaz, Islamabad</p>
        </div>
        <div class="text-xs text-gray-500">
          © 2026 {{ business.title }}. All rights reserved.
        </div>
      </div>
    </footer>
  </div>
</template>
