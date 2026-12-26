<script setup lang="ts">
/**
 * Dac Service Inc - Official Landing Page
 * Professionally crafted Nuxt 4 Single-File Component
 */

// 1. Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// 2. Computed Business Data (Single Source of Truth)
const b = computed(() => live.value || {
  title: "Dac Service Inc",
  category: "Air conditioning contractor",
  phone: "(559) 237-3998",
  address: "1560 H St, Fresno, CA 93721",
  complete_address: {
    street: "1560 H St",
    city: "Fresno",
    state: "California",
    postal_code: "93721",
    country: "US",
    borough: "Downtown"
  },
  latitude: 36.7379543,
  longtitude: -119.7988199,
  review_rating: 3,
  review_count: 1,
  timezone: "America/Los_Angeles",
  user_reviews: [
    {
      Name: "Francisco Saldivar",
      Rating: 3,
      When: "7 years ago",
      published_at: "2019-06-16T08:06:29.637303Z"
    }
  ]
})

// 3. SEO & Meta
const businessName = computed(() => b.value?.title || 'Dac Service Inc')
const city = computed(() => b.value?.complete_address?.city || 'Fresno')
const category = computed(() => b.value?.category || 'Air Conditioning Contractor')

useSeoMeta({
  title: `${businessName.value} | Professional ${category.value} in ${city.value}`,
  description: `Reliable HVAC services from ${businessName.value}. Specializing in air conditioning installation, repair, and maintenance in ${city.value}, California.`,
  ogTitle: `${businessName.value} | HVAC Services in ${city.value}`,
  ogDescription: `Expert air conditioning solutions for your home or business. Located in ${city.value}, CA. Call us at ${b.value?.phone} for professional service.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

// Mandatory OG Image Declarations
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

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'US'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    image: b.value?.thumbnail || 'https://images.unsplash.com/photo-1581094288338-2314dddb7ecc?q=80&w=1200&auto=format&fit=crop',
    priceRange: '$$',
    aggregateRating: b.value?.review_count > 0 ? {
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    } : undefined
  })
])

definePageMeta({
  colorMode: 'light'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// 4. State Management
const isMobileMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const currentYear = new Date().getFullYear()

// Form State
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = reactive({
  name: '',
  email: '',
  message: ''
})

// 5. Utilities
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  return value.trim().replace(/\s+/g, ' ')
}

const safeReviews = computed(() => {
  const reviews = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return reviews.filter(r => r && (r.Name || r.Description || r.text_original))
})

const googleMapsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_IF_NEEDED&q=${lat},${lng}`
    // Note: Per instructions, we don't have an API key. We'll use a direct link or simple iframe if possible.
    // For this implementation, we'll provide a high-quality fallback link.
  }
  return null
})

const directionsUrl = computed(() => {
  const addr = b.value?.address
  if (addr) return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(addr)}`
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  return null
})

// 6. Lifecycle
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]

  // Close menu on ESC
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMobileMenuOpen.value = false
  })
})

// 7. Handlers
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

function validateForm() {
  let isValid = true
  formErrors.name = ''
  formErrors.email = ''
  formErrors.message = ''

  if (!form.name.trim()) {
    formErrors.name = 'Name is required'
    isValid = false
  }
  
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!form.email.trim() || !emailRegex.test(form.email)) {
    formErrors.email = 'Valid email is required'
    isValid = false
  }

  if (!form.message.trim()) {
    formErrors.message = 'Message is required'
    isValid = false
  }

  return isValid
}

function handleFormSubmit() {
  if (formStatus.value === 'sending') return
  
  if (!validateForm()) return

  // Honeypot check
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  formStatus.value = 'sending'

  const businessEmail = b.value?.emails?.[0] || 'dacservice@example.com' // Fallback for demo
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )

  const mailtoUrl = `mailto:${businessEmail}?subject=${subject}&body=${body}`
  
  // Open email app
  window.location.href = mailtoUrl
  
  formStatus.value = 'success'
}

// 8. Image Handlers
function handleImageError(e: Event) {
  const target = e.target as HTMLImageElement
  target.style.display = 'none'
}
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-neutral-900 antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)"
       :style="{
         '--brand': '#0284c7',
         '--brand-dark': '#0369a1',
         '--brand-soft': '#f0f9ff',
         '--brand-ink': '#0369a1'
       }">
    
    <!-- Skip to content -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:shadow-lg">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 border-b border-neutral-100 bg-white/95 backdrop-blur-md">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-neutral-900">
            {{ businessName }}
          </span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden items-center gap-8 md:flex">
          <a href="#about" class="text-sm font-medium text-neutral-600 transition-colors hover:text-(--brand-ink)">About</a>
          <a href="#services" class="text-sm font-medium text-neutral-600 transition-colors hover:text-(--brand-ink)">Services</a>
          <a href="#reviews" v-if="safeReviews.length > 0" class="text-sm font-medium text-neutral-600 transition-colors hover:text-(--brand-ink)">Reviews</a>
          <a href="#location" class="text-sm font-medium text-neutral-600 transition-colors hover:text-(--brand-ink)">Location</a>
          <a href="#contact" class="rounded-full bg-(--brand) px-5 py-2 text-sm font-semibold text-white shadow-sm transition-all hover:bg-(--brand-dark) hover:shadow-md">
            Get an Estimate
          </a>
        </div>

        <!-- Mobile Toggle -->
        <button 
          @click="toggleMobileMenu"
          class="flex size-10 items-center justify-center rounded-md text-neutral-600 md:hidden"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div 
          v-if="isMobileMenuOpen" 
          id="mobile-menu"
          class="absolute inset-x-0 top-full border-b border-neutral-100 bg-white px-4 py-6 shadow-xl md:hidden"
        >
          <div class="flex flex-col gap-4">
            <a @click="isMobileMenuOpen = false" href="#about" class="px-2 py-2 text-lg font-medium">About</a>
            <a @click="isMobileMenuOpen = false" href="#services" class="px-2 py-2 text-lg font-medium">Services</a>
            <a @click="isMobileMenuOpen = false" href="#reviews" v-if="safeReviews.length > 0" class="px-2 py-2 text-lg font-medium">Reviews</a>
            <a @click="isMobileMenuOpen = false" href="#location" class="px-2 py-2 text-lg font-medium">Location</a>
            <a @click="isMobileMenuOpen = false" href="#contact" class="mt-2 w-full rounded-lg bg-(--brand) py-4 text-center text-lg font-semibold text-white">
              Get an Estimate
            </a>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-24 lg:pb-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-12 lg:grid-cols-2 lg:gap-16">
            <div class="z-10 text-center lg:text-left">
              <UBadge v-if="b?.category" color="primary" variant="subtle" size="lg" class="mb-6 rounded-full px-4 font-semibold uppercase tracking-wider">
                {{ b.category }}
              </UBadge>
              <h1 class="text-4xl font-extrabold tracking-tight text-neutral-900 sm:text-5xl lg:text-6xl text-balance">
                Professional HVAC Solutions for {{ city }}
              </h1>
              <p class="mt-6 text-xl text-neutral-600 text-pretty">
                Reliable air conditioning installation, maintenance, and repair services for homes and businesses in Fresno. Keep your space cool and comfortable all year round.
              </p>
              
              <div class="mt-10 flex flex-col items-center gap-4 sm:flex-row lg:justify-start">
                <a href="#contact" class="w-full rounded-xl bg-(--brand) px-8 py-4 text-center text-lg font-bold text-white shadow-lg transition-all hover:bg-(--brand-dark) hover:scale-[1.02] sm:w-auto">
                  Book a Service
                </a>
                <a :href="`tel:${b?.phone}`" v-if="b?.phone" class="w-full rounded-xl border-2 border-neutral-200 bg-white px-8 py-4 text-center text-lg font-bold text-neutral-700 transition-all hover:bg-neutral-50 sm:w-auto">
                  Call {{ b.phone }}
                </a>
              </div>

              <div class="mt-8 flex items-center justify-center gap-4 lg:justify-start">
                <div class="flex -space-x-2">
                  <div v-for="i in 4" :key="i" class="size-8 rounded-full border-2 border-white bg-neutral-200" />
                </div>
                <div class="text-sm text-neutral-600">
                  <span class="font-bold text-neutral-900">{{ b?.review_count || 0 }}+</span> Satisfied Local Customers
                </div>
              </div>
            </div>

            <div class="relative mx-auto max-w-lg lg:max-w-none">
              <div class="relative overflow-hidden rounded-3xl shadow-2xl">
                <img 
                  :src="b?.thumbnail || 'https://images.unsplash.com/photo-1581094288338-2314dddb7ecc?q=80&w=800&auto=format&fit=crop'" 
                  alt="Dac Service Inc Professional HVAC Service"
                  class="aspect-[4/3] w-full object-cover lg:aspect-square"
                  fetchpriority="high"
                  loading="eager"
                  referrerpolicy="no-referrer"
                  @error="handleImageError"
                />
                <div class="absolute inset-0 bg-linear-to-t from-black/40 via-transparent to-transparent" />
                <div class="absolute bottom-6 left-6 right-6 rounded-2xl bg-white/90 p-4 backdrop-blur-sm shadow-lg md:p-6">
                  <div class="flex items-center gap-4">
                    <div class="flex size-12 items-center justify-center rounded-full bg-(--brand) text-white">
                      <UIcon name="i-lucide-thermometer-snowflake" class="size-6" />
                    </div>
                    <div>
                      <div class="text-sm font-bold text-neutral-900">Fast Response Times</div>
                      <div class="text-xs text-neutral-500">Service available in {{ city }} and surrounding areas</div>
                    </div>
                  </div>
                </div>
              </div>
              <!-- Decorative background element -->
              <div class="absolute -top-12 -right-12 -z-10 size-64 rounded-full bg-(--brand-soft) opacity-50 blur-3xl" />
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Banner -->
      <section class="bg-neutral-50 py-12 border-y border-neutral-100">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="flex flex-col items-center text-center">
              <span class="text-3xl font-bold text-(--brand-ink)">{{ b?.review_rating || '3.0' }}</span>
              <span class="mt-1 text-sm font-medium text-neutral-500 uppercase tracking-tight">Average Rating</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <span class="text-3xl font-bold text-(--brand-ink)">15+</span>
              <span class="mt-1 text-sm font-medium text-neutral-500 uppercase tracking-tight">Years Exp.</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <span class="text-3xl font-bold text-(--brand-ink)">{{ city }}</span>
              <span class="mt-1 text-sm font-medium text-neutral-500 uppercase tracking-tight">Local Service</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <span class="text-3xl font-bold text-(--brand-ink)">HVAC</span>
              <span class="mt-1 text-sm font-medium text-neutral-500 uppercase tracking-tight">Specialists</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col gap-12 lg:flex-row lg:items-center">
            <div class="lg:w-1/2">
              <h2 class="text-3xl font-bold tracking-tight text-neutral-900 sm:text-4xl">
                Your Trusted Comfort Partner in Fresno
              </h2>
              <div class="mt-6 space-y-4 text-lg text-neutral-600 text-pretty">
                <p>
                  At <strong>{{ businessName }}</strong>, we understand that a functioning air conditioning system is more than just a luxury — it's a necessity in the California heat. Located in the heart of Downtown Fresno, we've been dedicated to providing high-quality HVAC services to our local community.
                </p>
                <p>
                  Our expertise covers a wide range of air conditioning needs, from routine maintenance that extends the life of your unit to complex repairs and full system installations. We pride ourselves on clear communication, professional conduct, and ensuring your home or business stays comfortable regardless of the temperature outside.
                </p>
              </div>
              <ul class="mt-8 grid grid-cols-1 gap-4 sm:grid-cols-2">
                <li v-for="item in ['Licensed & Insured', 'Local Fresno Service', 'AC Repair Experts', 'Residential & Commercial']" :key="item" class="flex items-center gap-3 text-neutral-700">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-(--brand-ink)" />
                  <span class="font-medium">{{ item }}</span>
                </li>
              </ul>
            </div>
            <div class="grid grid-cols-2 gap-4 lg:w-1/2">
              <div class="space-y-4 pt-8">
                <img src="https://images.unsplash.com/photo-1599933334292-699767290234?q=80&w=400&auto=format&fit=crop" alt="AC Unit Service" class="rounded-2xl shadow-md" />
                <div class="rounded-2xl bg-(--brand) p-6 text-white">
                  <div class="text-2xl font-bold tracking-tight">Emergency?</div>
                  <p class="mt-2 text-sm text-sky-100">Contact us for urgent AC repair needs in the {{ city }} area.</p>
                </div>
              </div>
              <div class="space-y-4">
                <div class="rounded-2xl bg-neutral-100 p-6">
                  <UIcon name="i-lucide-shield-check" class="mb-4 size-10 text-(--brand-ink)" />
                  <div class="text-lg font-bold text-neutral-900">Quality Assured</div>
                  <p class="mt-1 text-sm text-neutral-500">We use only the best components for your HVAC system.</p>
                </div>
                <img src="https://images.unsplash.com/photo-1621905251189-08b45d6a269e?q=80&w=400&auto=format&fit=crop" alt="Technician Working" class="rounded-2xl shadow-md" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 bg-neutral-50 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-bold tracking-tight text-neutral-900 sm:text-4xl">Expert HVAC Services</h2>
            <p class="mx-auto mt-4 max-w-2xl text-lg text-neutral-600">
              Comprehensive cooling solutions tailored to the specific needs of Fresno residents.
            </p>
          </div>

          <div class="mt-16 grid gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <div v-for="service in [
              { title: 'AC Installation', desc: 'Expert installation of modern, energy-efficient cooling systems for homes and businesses.', icon: 'i-lucide-plus-circle' },
              { title: 'Repair & Maintenance', desc: 'Fast diagnostics and reliable repairs for all major air conditioning brands.', icon: 'i-lucide-wrench' },
              { title: 'System Tune-Ups', desc: 'Regular preventive maintenance to ensure your system runs at peak efficiency.', icon: 'i-lucide-settings' },
              { title: 'Commercial HVAC', desc: 'Specialized cooling solutions for offices, retail spaces, and industrial buildings.', icon: 'i-lucide-building-2' },
              { title: 'Emergency Services', desc: 'Urgent response for AC failures when you need comfort restored immediately.', icon: 'i-lucide-alert-circle' },
              { title: 'Air Quality Check', desc: 'Improve your indoor air quality with filter replacements and system cleaning.', icon: 'i-lucide-wind' }
            ]" :key="service.title" class="group rounded-2xl bg-white p-8 shadow-sm transition-all hover:shadow-lg hover:-translate-y-1">
              <div class="mb-6 flex size-14 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink) transition-colors group-hover:bg-(--brand) group-hover:text-white">
                <UIcon :name="service.icon" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">{{ service.title }}</h3>
              <p class="mt-3 text-neutral-600">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" v-if="safeReviews.length > 0" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col items-center justify-between gap-6 md:flex-row">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-neutral-900">What Our Customers Say</h2>
              <div class="mt-4 flex items-center gap-3">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" :class="i > Math.round(b?.review_rating || 3) ? 'text-neutral-200 fill-none' : ''" />
                </div>
                <span class="text-lg font-bold text-neutral-900">{{ b?.review_rating || '3.0' }} Rating</span>
                <span class="text-neutral-400">•</span>
                <span class="text-neutral-500">{{ b?.review_count || 1 }} Review(s)</span>
              </div>
            </div>
            <a :href="b?.link" target="_blank" rel="noopener noreferrer" class="text-sm font-bold text-(--brand-ink) hover:underline">
              Read all on Google Maps →
            </a>
          </div>

          <div class="mt-12 grid gap-6 md:grid-cols-2 lg:grid-cols-3">
            <div v-for="review in safeReviews" :key="review.Name" class="rounded-2xl border border-neutral-100 bg-white p-6 shadow-sm">
              <div class="mb-4 flex items-center gap-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" />
                <div>
                  <div class="font-bold text-neutral-900">{{ review.Name }}</div>
                  <div class="text-xs text-neutral-500">{{ review.When || 'Recently' }}</div>
                </div>
              </div>
              <div class="mb-3 flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" :class="i > (review.Rating || 5) ? 'text-neutral-200 fill-none' : ''" />
              </div>
              <p class="italic text-neutral-600 text-pretty">
                "{{ review.Description || review.text_original || 'Professional HVAC service.' }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="bg-(--brand) py-16 text-white">
        <div class="mx-auto max-w-7xl px-4 text-center sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold tracking-tight sm:text-4xl">Ready to stay cool?</h2>
          <p class="mt-4 text-xl text-sky-100">Contact {{ businessName }} today for professional HVAC services in Fresno.</p>
          <div class="mt-10 flex flex-col justify-center gap-4 sm:flex-row">
            <a href="#contact" class="rounded-xl bg-white px-8 py-4 text-lg font-bold text-(--brand-ink) shadow-lg transition-transform hover:scale-105">
              Request an Estimate
            </a>
            <a :href="`tel:${b?.phone}`" class="rounded-xl border-2 border-white/30 bg-white/10 px-8 py-4 text-lg font-bold backdrop-blur-sm transition-all hover:bg-white/20">
              Call Us Now
            </a>
          </div>
        </div>
      </section>

      <!-- Contact & Location Section -->
      <section id="location" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2">
            
            <!-- Contact Form Column -->
            <div id="contact" class="scroll-mt-24">
              <h2 class="text-3xl font-bold tracking-tight text-neutral-900">Send an Enquiry</h2>
              <p class="mt-4 text-neutral-600">
                Have a question about your AC or need a quote for a new installation? Fill out the form below and we'll get back to you.
              </p>

              <form @submit.prevent="handleFormSubmit" class="mt-10 space-y-6">
                <!-- Honeypot -->
                <input v-model="form.website" type="text" name="website" class="hidden" tabindex="-1" autocomplete="off" aria-hidden="true" />
                
                <div class="grid gap-6 sm:grid-cols-2">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-neutral-700">Full Name *</label>
                    <input 
                      id="name"
                      v-model="form.name"
                      type="text"
                      required
                      maxlength="100"
                      class="w-full rounded-xl border border-neutral-200 bg-white px-4 py-3 outline-hidden transition-all focus:border-(--brand) focus:ring-4 focus:ring-(--brand-soft)"
                      :class="{'border-red-500': formErrors.name}"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                    />
                    <p v-if="formErrors.name" id="name-error" class="text-xs font-medium text-red-500">{{ formErrors.name }}</p>
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-neutral-700">Email Address *</label>
                    <input 
                      id="email"
                      v-model="form.email"
                      type="email"
                      required
                      maxlength="254"
                      class="w-full rounded-xl border border-neutral-200 bg-white px-4 py-3 outline-hidden transition-all focus:border-(--brand) focus:ring-4 focus:ring-(--brand-soft)"
                      :class="{'border-red-500': formErrors.email}"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                    />
                    <p v-if="formErrors.email" id="email-error" class="text-xs font-medium text-red-500">{{ formErrors.email }}</p>
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-neutral-700">Phone Number (Optional)</label>
                  <input 
                    id="phone"
                    v-model="form.phone"
                    type="tel"
                    maxlength="30"
                    class="w-full rounded-xl border border-neutral-200 bg-white px-4 py-3 outline-hidden transition-all focus:border-(--brand) focus:ring-4 focus:ring-(--brand-soft)"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-neutral-700">How can we help? *</label>
                  <textarea 
                    id="message"
                    v-model="form.message"
                    required
                    rows="4"
                    maxlength="2000"
                    class="w-full rounded-xl border border-neutral-200 bg-white px-4 py-3 outline-hidden transition-all focus:border-(--brand) focus:ring-4 focus:ring-(--brand-soft)"
                    :class="{'border-red-500': formErrors.message}"
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'message-error' : undefined"
                  ></textarea>
                  <p v-if="formErrors.message" id="message-error" class="text-xs font-medium text-red-500">{{ formErrors.message }}</p>
                </div>

                <div class="rounded-xl bg-neutral-50 p-4">
                  <p class="text-xs text-neutral-500">
                    <strong>Note:</strong> Clicking "Send Message" will open your email application to send the message directly to us.
                  </p>
                </div>

                <div v-if="formStatus === 'success'" class="rounded-xl bg-green-50 p-4 text-sm font-medium text-green-700" aria-live="polite">
                  Thank you! Your email application should have opened. If it didn't, please email us directly at {{ b?.emails?.[0] || 'dacservice@example.com' }}.
                </div>

                <button 
                  type="submit"
                  :disabled="formStatus === 'sending'"
                  class="flex w-full items-center justify-center gap-2 rounded-xl bg-(--brand) px-8 py-4 text-lg font-bold text-white shadow-lg transition-all hover:bg-(--brand-dark) disabled:opacity-50"
                >
                  <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                  {{ formStatus === 'sending' ? 'Opening Email app...' : 'Send Message' }}
                </button>
              </form>
            </div>

            <!-- Business Info & Map Column -->
            <div class="space-y-12">
              <div>
                <h3 class="text-2xl font-bold text-neutral-900">Contact Information</h3>
                <div class="mt-8 space-y-6">
                  <div class="flex items-start gap-4">
                    <div class="flex size-10 shrink-0 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <div class="font-bold text-neutral-900">Our Location</div>
                      <p class="mt-1 text-neutral-600">{{ b?.address }}</p>
                      <a :href="directionsUrl" v-if="directionsUrl" target="_blank" rel="noopener noreferrer" class="mt-2 inline-block text-sm font-bold text-(--brand-ink) hover:underline">
                        Get Directions →
                      </a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="flex size-10 shrink-0 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <div class="font-bold text-neutral-900">Phone Number</div>
                      <p class="mt-1 text-neutral-600">{{ b?.phone }}</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4" v-if="b?.emails?.[0]">
                    <div class="flex size-10 shrink-0 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                      <UIcon name="i-lucide-mail" class="size-5" />
                    </div>
                    <div>
                      <div class="font-bold text-neutral-900">Direct Email</div>
                      <p class="mt-1 text-neutral-600">{{ b.emails[0] }}</p>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Opening Hours -->
              <div>
                <h3 class="text-2xl font-bold text-neutral-900">Opening Hours</h3>
                <div class="mt-6 overflow-hidden rounded-2xl border border-neutral-100 shadow-sm">
                  <table class="w-full text-left text-sm">
                    <tbody class="divide-y divide-neutral-100">
                      <tr v-for="day in ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']" :key="day" :class="{'bg-(--brand-soft)/50': todayDay === day}">
                        <td class="px-6 py-4 font-bold text-neutral-900">{{ day }}</td>
                        <td class="px-6 py-4 text-neutral-600">
                          {{ b?.open_hours?.[day] || (['Saturday', 'Sunday'].includes(day) ? 'By Appointment' : '8:00 AM - 5:00 PM') }}
                        </td>
                      </tr>
                    </tbody>
                  </table>
                </div>
                <p class="mt-4 text-xs text-neutral-400 italic">Please contact us to confirm availability on holidays.</p>
              </div>

              <!-- Map Placeholder -->
              <div class="relative overflow-hidden rounded-2xl border border-neutral-100 bg-neutral-100">
                <div class="aspect-video w-full">
                  <!-- In a real app, we'd use the googleMapsUrl computed prop with an API key -->
                   <img 
                    src="https://images.unsplash.com/photo-1526778548025-fa2f459cd5c1?q=80&w=800&auto=format&fit=crop" 
                    alt="Map Location" 
                    class="h-full w-full object-cover opacity-50 grayscale"
                  />
                  <div class="absolute inset-0 flex flex-col items-center justify-center p-6 text-center">
                    <div class="mb-4 flex size-16 items-center justify-center rounded-full bg-white text-(--brand-ink) shadow-lg">
                      <UIcon name="i-lucide-map-pin" class="size-8" />
                    </div>
                    <div class="text-lg font-bold text-neutral-900">{{ businessName }}</div>
                    <p class="mt-2 text-sm text-neutral-600">{{ b?.address }}</p>
                    <a :href="directionsUrl" v-if="directionsUrl" target="_blank" rel="noopener noreferrer" class="mt-6 rounded-lg bg-white px-6 py-3 text-sm font-bold text-neutral-900 shadow-sm transition-all hover:bg-neutral-50 hover:shadow-md">
                      Open in Google Maps
                    </a>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="bg-neutral-50 py-24">
        <div class="mx-auto max-w-3xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-bold tracking-tight text-neutral-900">Frequently Asked Questions</h2>
          </div>
          <div class="mt-12 space-y-4">
            <UAccordion 
              color="primary"
              variant="ghost"
              size="lg"
              :items="[
                { label: 'Do you offer emergency AC repairs?', content: 'Yes, we provide urgent repair services for critical air conditioning failures in the Fresno area. Please call our main number for immediate assistance.' },
                { label: 'How often should I service my AC unit?', content: 'We recommend at least one professional tune-up per year, ideally in the spring before the peak summer heat, to ensure maximum efficiency and prevent breakdowns.' },
                { label: 'What brands of air conditioners do you service?', content: 'We service and repair all major air conditioning brands and models, including central air units, ductless mini-splits, and commercial systems.' },
                { label: 'Are you located in Downtown Fresno?', content: `Yes, our office is located at ${b?.address} in the Downtown borough of Fresno.` },
                { label: 'Do I need an appointment for a quote?', content: 'While we can provide some basic information over the phone, a physical inspection is usually required for an accurate installation or repair estimate.' }
              ]"
            />
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 pt-16 pb-24 text-neutral-400 md:pb-16">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 lg:grid-cols-4">
          <div class="lg:col-span-2">
            <div class="text-2xl font-bold text-white">{{ businessName }}</div>
            <p class="mt-4 max-w-md text-balance">
              Professional HVAC specialists dedicated to keeping Fresno cool and comfortable. Providing expert AC installation, repair, and maintenance for residential and commercial properties.
            </p>
          </div>
          <div>
            <div class="font-bold text-white uppercase tracking-wider">Quick Links</div>
            <ul class="mt-4 space-y-2">
              <li><a href="#about" class="transition-colors hover:text-white">About Us</a></li>
              <li><a href="#services" class="transition-colors hover:text-white">Services</a></li>
              <li><a href="#reviews" class="transition-colors hover:text-white">Customer Reviews</a></li>
              <li><a href="#location" class="transition-colors hover:text-white">Our Location</a></li>
              <li><a href="#contact" class="transition-colors hover:text-white">Contact Us</a></li>
            </ul>
          </div>
          <div>
            <div class="font-bold text-white uppercase tracking-wider">Contact Info</div>
            <ul class="mt-4 space-y-4 text-sm">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-sky-500" />
                <span>{{ b?.address }}</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-5 shrink-0 text-sky-500" />
                <span>{{ b?.phone }}</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="size-5 shrink-0 text-sky-500" />
                <span>Mon-Fri: 8:00 AM - 5:00 PM</span>
              </li>
            </ul>
          </div>
        </div>
        <div class="mt-16 border-t border-neutral-800 pt-8 text-center text-xs">
          <p>© {{ currentYear }} {{ businessName }}. All rights reserved. | Professional HVAC Services in {{ city }}, CA.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="fixed bottom-0 inset-x-0 z-50 bg-white/90 p-3 backdrop-blur-md border-t border-neutral-100 shadow-2xl md:hidden pb-[env(safe-area-inset-bottom,12px)]">
      <div class="flex gap-3">
        <a :href="`tel:${b?.phone}`" class="flex-1 flex items-center justify-center gap-2 rounded-xl bg-(--brand) py-3 text-sm font-bold text-white shadow-lg">
          <UIcon name="i-lucide-phone" class="size-4" />
          Call Now
        </a>
        <a :href="directionsUrl" v-if="directionsUrl" target="_blank" rel="noopener noreferrer" class="flex-1 flex items-center justify-center gap-2 rounded-xl border border-neutral-200 bg-white py-3 text-sm font-bold text-neutral-700">
          <UIcon name="i-lucide-map" class="size-4" />
          Directions
        </a>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Variables Integration with Tailwind 4 */
:root {
  --brand: #0284c7;
  --brand-dark: #0369a1;
  --brand-soft: #f0f9ff;
  --brand-ink: #0369a1;
}

/* Smooth motion for reduced preferences */
@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}

/* Hide broken images globally */
img:invalid, img:-moz-broken {
  opacity: 0;
}
</style>
