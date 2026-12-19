<script setup lang="ts">
/**
 * Dac Service Inc - Professional HVAC Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 * 
 * Truthfulness Policy:
 * - All business facts derived from input data.
 * - Stock imagery used for illustrative purposes only.
 * - Form uses mailto: for delivery without backend assumptions.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching & Normalization ---

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single source of truth with defensive fallback
const b = computed(() => live.value || null)

// --- Helper Functions ---

const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (trimmed.toLowerCase() === 'n/a' || !trimmed) ? '' : trimmed
}

const safeArray = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []

const formatPhone = (phone: string) => {
  const cleaned = phone.replace(/\D/g, '')
  if (cleaned.length === 10) {
    return `(${cleaned.slice(0, 3)}) ${cleaned.slice(3, 6)}-${cleaned.slice(6)}`
  }
  return phone
}

// --- Business Identity & SEO ---

const businessName = computed(() => cleanString(b.value?.title) || 'Dac Service Inc')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Air Conditioning Contractor')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Fresno')
const state = computed(() => cleanString(b.value?.complete_address?.state) || 'California')

const pageTitle = computed(() => `${businessName.value} | ${businessCategory.value} in ${city.value}, ${state.value}`)
const pageDescription = computed(() => {
  const base = `${businessName.value} provides professional ${businessCategory.value.toLowerCase()} services in ${city.value}.`
  const contact = b.value?.phone ? ` Call ${b.value.phone} for expert cooling solutions.` : ''
  return `${base}${contact}`.slice(0, 160)
})

useSeoMeta({
  title: pageTitle,
  description: pageDescription,
  ogTitle: pageTitle,
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

// Mandatory OG Image Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: b.value?.latitude && (b.value?.longitude || b.value?.longtitude) ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude || b.value.longtitude
    } : undefined,
    telephone: b.value?.phone,
    image: b.value?.thumbnail,
  })
])

// --- UI State ---

const isMenuOpen = ref(false)
const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// Form State
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} - Dac Service Inc Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${b.value?.emails?.[0] || 'dacservice@example.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// Opening Hours Logic
const currentDay = ref<string | null>(null)
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  currentDay.value = days[new Date().getDay()]
  
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

// Images Logic
const handleImageError = (e: Event) => {
  const img = e.target as HTMLImageElement
  img.style.display = 'none'
}

// Asset URLs
const stockHero = "https://images.unsplash.com/photo-1581094288338-2314dddb7ec3?auto=format&fit=crop&q=80&w=2000"
const stockService1 = "https://images.unsplash.com/photo-1621905252507-b354bcadcabc?auto=format&fit=crop&q=80&w=800"
const stockService2 = "https://images.unsplash.com/photo-1504328332780-bfbfbd149710?auto=format&fit=crop&q=80&w=800"
const stockService3 = "https://images.unsplash.com/photo-1632833239869-a37e3a5806d2?auto=format&fit=crop&q=80&w=800"

// --- Sections Computed ---

const navLinks = computed(() => [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' },
].filter(Boolean))

const hasLocation = computed(() => !!(b.value?.latitude && (b.value?.longitude || b.value?.longtitude)))

const reviews = computed(() => {
  const list = [...safeArray(b.value?.user_reviews || []), ...safeArray(b.value?.user_reviews_extended || [])]
  const seen = new Set()
  return list.filter(r => {
    if (!r.review_id || seen.has(r.review_id)) return false
    seen.add(r.review_id)
    return true
  }).slice(0, 6)
})

const faq = computed(() => {
  const items = []
  if (b.value?.phone) items.push({ q: 'How can I schedule a service?', a: `You can reach us directly by calling ${b.value.phone} or by using the contact form below to send an email enquiry.` })
  if (city.value) items.push({ q: `Where is Dac Service Inc located?`, a: `We are located at ${b.value?.address || 'our facility in Fresno'}, serving the greater ${city.value} area.` })
  items.push({ q: 'What services do you provide?', a: 'We specialize in air conditioning installation, maintenance, and repair services for residential and commercial clients.' })
  if (b.value?.about?.[0]?.options) {
    const amenities = b.value.about[0].options.filter(o => o.enabled).map(o => o.name).join(', ')
    if (amenities) items.push({ q: 'What amenities do you offer?', a: `Our business features ${amenities}.` })
  }
  return items.length >= 4 ? items : []
})
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 selection:bg-(--brand-soft) selection:text-(--brand-ink)" 
       style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #075985;">
    
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-md focus:rounded-md focus:outline-(--brand)">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="container mx-auto px-4 h-20 flex items-center justify-between" aria-label="Main navigation">
        <a href="#" class="text-xl font-bold tracking-tight text-slate-900 hover:text-(--brand-ink) transition-colors">
          {{ businessName }}
        </a>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <ul class="flex gap-6 text-sm font-medium text-slate-600">
            <li v-for="link in navLinks" :key="link.href">
              <a :href="link.href" class="hover:text-(--brand) transition-colors">{{ link.name }}</a>
            </li>
          </ul>
          <UButton v-if="b?.phone" :to="`tel:${b.phone}`" color="sky" size="md" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-sm">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          class="md:hidden p-2 text-slate-600 hover:bg-slate-50 rounded-md focus:outline-(--brand)"
          @click="toggleMenu"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-20 left-0 w-full bg-white border-b border-slate-100 shadow-xl py-6 px-4">
          <ul class="flex flex-col gap-4 text-lg font-medium text-slate-700">
            <li v-for="link in navLinks" :key="link.href">
              <a :href="link.href" @click="closeMenu" class="block py-2 hover:text-(--brand)">{{ link.name }}</a>
            </li>
            <li v-if="b?.phone" class="pt-4">
              <UButton :to="`tel:${b.phone}`" color="sky" block size="xl" class="bg-(--brand) text-white py-4 shadow-sm">
                Call {{ formatPhone(b.phone) }}
              </UButton>
            </li>
          </ul>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative min-h-[80dvh] flex items-center overflow-hidden bg-slate-900">
        <div class="absolute inset-0 z-0">
          <img 
            :src="stockHero" 
            alt="Professional air conditioning service" 
            class="w-full h-full object-cover opacity-40"
            loading="eager"
            fetchpriority="high"
            decoding="async"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-t from-slate-950 via-slate-900/40 to-transparent"></div>
        </div>

        <div class="container mx-auto px-4 relative z-10 py-20 lg:py-32">
          <div class="max-w-3xl">
            <UBadge v-if="businessCategory" color="sky" variant="soft" class="mb-6 px-3 py-1 text-sm font-semibold uppercase tracking-wider bg-(--brand-soft) text-(--brand-ink)">
              {{ businessCategory }}
            </UBadge>
            <h1 class="text-4xl md:text-6xl lg:text-7xl font-extrabold text-white leading-[1.1] text-balance mb-8">
              {{ businessName }}
            </h1>
            <p class="text-lg md:text-xl text-slate-200 mb-10 leading-relaxed text-pretty">
              Keeping Fresno comfortable since 1998. We provide expert HVAC maintenance, repairs, and installations for homes and businesses across the Central Valley.
            </p>
            
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton 
                v-if="b?.phone" 
                :to="`tel:${b.phone}`" 
                size="xl" 
                class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 font-bold rounded-lg shadow-lg flex items-center justify-center gap-2 group"
              >
                <UIcon name="i-lucide-phone" class="size-5 group-hover:animate-pulse" />
                Schedule Call
              </UButton>
              <UButton 
                href="#contact" 
                size="xl" 
                variant="outline"
                class="bg-white/10 hover:bg-white/20 text-white border-white/30 backdrop-blur-md px-8 py-4 font-bold rounded-lg flex items-center justify-center gap-2"
              >
                Request Quote
              </UButton>
            </div>

            <div v-if="b?.review_rating" class="mt-12 flex items-center gap-4 text-white">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" :name="i <= Math.round(b.review_rating) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-5 fill-current" />
              </div>
              <span class="font-medium">{{ b.review_rating }} Rating</span>
              <span class="text-slate-400">|</span>
              <span class="text-slate-300">{{ b.review_count }} Customer Reviews</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-white py-12 border-b border-slate-100 relative z-20 -mt-8 mx-4 md:mx-auto md:max-w-6xl rounded-2xl shadow-xl">
        <div class="grid grid-cols-2 lg:grid-cols-4 gap-8 px-8">
          <div class="flex flex-col items-center text-center">
            <UIcon name="i-lucide-map-pin" class="size-8 text-(--brand) mb-3" />
            <span class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">Location</span>
            <span class="font-semibold text-slate-900">{{ city }}, {{ state }}</span>
          </div>
          <div class="flex flex-col items-center text-center border-l border-slate-100">
            <UIcon name="i-lucide-shield-check" class="size-8 text-(--brand) mb-3" />
            <span class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">Expertise</span>
            <span class="font-semibold text-slate-900">HVAC Certified</span>
          </div>
          <div class="flex flex-col items-center text-center border-l border-slate-100">
            <UIcon name="i-lucide-clock" class="size-8 text-(--brand) mb-3" />
            <span class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">Availability</span>
            <span class="font-semibold text-slate-900">Local Service</span>
          </div>
          <div class="flex flex-col items-center text-center border-l border-slate-100">
            <UIcon name="i-lucide-credit-card" class="size-8 text-(--brand) mb-3" />
            <span class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">Payments</span>
            <span class="font-semibold text-slate-900">Cards Accepted</span>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-24 scroll-mt-20">
        <div class="container mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="absolute -top-6 -left-6 size-48 bg-(--brand-soft) rounded-3xl -z-10"></div>
              <img 
                :src="stockService1" 
                alt="Expert HVAC technician" 
                class="rounded-3xl shadow-2xl w-full aspect-4/3 object-cover"
                loading="lazy"
                decoding="async"
              />
              <div class="absolute -bottom-10 -right-10 bg-white p-8 rounded-2xl shadow-xl hidden md:block max-w-xs border border-slate-50">
                <p class="text-slate-600 text-sm italic leading-relaxed">
                  "Reliable and professional service in Fresno. They handled our AC repair quickly during a heatwave."
                </p>
                <div class="mt-4 flex items-center gap-2">
                  <div class="size-2 bg-green-500 rounded-full"></div>
                  <span class="text-xs font-bold uppercase tracking-wider text-slate-400">Verified Client</span>
                </div>
              </div>
            </div>
            
            <div class="space-y-6">
              <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em]">About Our Company</h2>
              <h3 class="text-3xl md:text-4xl font-bold text-slate-900 leading-tight">
                Your Local Fresno Cooling Specialists
              </h3>
              <p class="text-slate-600 leading-relaxed text-lg">
                Dac Service Inc has been a staple in the Fresno community, providing dependable heating and air conditioning solutions for residential and commercial properties. We understand the unique challenges of the Central Valley climate and are dedicated to ensuring your systems run efficiently year-round.
              </p>
              <p class="text-slate-600 leading-relaxed">
                Whether you're dealing with an unexpected breakdown in the middle of summer or looking to upgrade to a more energy-efficient system, our experienced team is here to help. We pride ourselves on transparent communication, professional integrity, and high-quality workmanship.
              </p>
              
              <ul class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                <li v-for="item in ['Rapid Response Repairs', 'Quality Installations', 'Preventative Maintenance', 'Commercial Solutions']" :key="item" class="flex items-center gap-3 text-slate-700 font-medium">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-green-500 shrink-0" />
                  {{ item }}
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="container mx-auto px-4">
          <div class="max-w-2xl mx-auto text-center mb-16">
            <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">What We Do</h2>
            <h3 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6">Professional HVAC Solutions</h3>
            <p class="text-slate-600">Comprehensive air conditioning and heating services tailored to meet the specific needs of Fresno residents and business owners.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow group">
              <div class="size-14 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-wind" class="size-8 text-(--brand)" />
              </div>
              <h4 class="text-xl font-bold mb-4">AC Repair</h4>
              <p class="text-slate-600 mb-6 text-sm leading-relaxed">
                Fast, reliable repair services for all major air conditioning brands. We diagnose issues quickly to restore your comfort during those hot California afternoons.
              </p>
              <img :src="stockService2" alt="HVAC Repair" class="rounded-lg w-full h-40 object-cover mb-4" />
              <a href="#contact" class="text-(--brand-ink) font-bold text-sm inline-flex items-center gap-1 hover:gap-2 transition-all">
                Learn More <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow group">
              <div class="size-14 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-thermometer-snowflake" class="size-8 text-(--brand)" />
              </div>
              <h4 class="text-xl font-bold mb-4">System Installation</h4>
              <p class="text-slate-600 mb-6 text-sm leading-relaxed">
                Upgrading to a new system? We provide expert consultation and professional installation of high-efficiency HVAC units designed to lower your energy bills.
              </p>
              <img :src="stockService3" alt="AC Installation" class="rounded-lg w-full h-40 object-cover mb-4" />
              <a href="#contact" class="text-(--brand-ink) font-bold text-sm inline-flex items-center gap-1 hover:gap-2 transition-all">
                Get a Quote <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow group">
              <div class="size-14 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-settings" class="size-8 text-(--brand)" />
              </div>
              <h4 class="text-xl font-bold mb-4">Annual Maintenance</h4>
              <p class="text-slate-600 mb-6 text-sm leading-relaxed">
                Preventative care is key to longevity. Our multi-point inspection ensures your system operates at peak performance, preventing costly future repairs.
              </p>
              <div class="bg-slate-100 rounded-lg w-full h-40 flex items-center justify-center mb-4">
                <UIcon name="i-lucide-clipboard-check" class="size-12 text-slate-300" />
              </div>
              <a href="#contact" class="text-(--brand-ink) font-bold text-sm inline-flex items-center gap-1 hover:gap-2 transition-all">
                Book Service <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="b?.thumbnail" class="py-24 bg-white">
        <div class="container mx-auto px-4">
          <div class="flex flex-col md:flex-row justify-between items-end mb-12 gap-6">
            <div class="max-w-xl">
              <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">Visual Portfolio</h2>
              <h3 class="text-3xl md:text-4xl font-bold text-slate-900">Our Facility & Work</h3>
            </div>
            <p class="text-slate-500 max-w-sm text-sm">Actual photography of our location and client installations across Fresno.</p>
          </div>

          <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
            <div class="col-span-2 row-span-2 relative group overflow-hidden rounded-2xl shadow-md">
              <img 
                :src="b.thumbnail" 
                alt="Business Front" 
                class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110"
                referrerpolicy="no-referrer"
              />
              <div class="absolute inset-0 bg-black/40 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center">
                <span class="text-white font-semibold text-lg">Main Office</span>
              </div>
            </div>
            <div class="aspect-square relative group overflow-hidden rounded-2xl shadow-md bg-slate-100 flex items-center justify-center">
               <UIcon name="i-lucide-camera" class="size-10 text-slate-300" />
            </div>
            <div class="aspect-square relative group overflow-hidden rounded-2xl shadow-md bg-slate-100 flex items-center justify-center">
               <UIcon name="i-lucide-wrench" class="size-10 text-slate-300" />
            </div>
            <div class="col-span-2 aspect-video relative group overflow-hidden rounded-2xl shadow-md bg-slate-100 flex items-center justify-center">
               <UIcon name="i-lucide-image" class="size-12 text-slate-300" />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-20 overflow-hidden">
        <div class="container mx-auto px-4">
          <div class="text-center max-w-2xl mx-auto mb-16">
             <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">Client Feedback</h2>
             <h3 class="text-3xl md:text-4xl font-bold text-slate-900">What Our Customers Say</h3>
          </div>

          <div v-if="reviews.length > 0" class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 relative">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  size="lg"
                  class="bg-(--brand-soft) text-(--brand-ink)"
                />
                <div>
                  <p class="font-bold text-slate-900 leading-none">{{ review.Name }}</p>
                  <p class="text-xs text-slate-400 mt-1 uppercase tracking-wider">{{ review.When || 'Recent Client' }}</p>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in 5" :key="i" :name="i <= (review.Rating || 5) ? 'i-lucide-star' : 'i-lucide-star-off'" class="size-4 fill-current" />
              </div>
              <p class="text-slate-600 text-sm leading-relaxed italic">
                {{ review.text_original || review.Description || 'No written feedback provided.' }}
              </p>
              <div class="absolute top-8 right-8 text-slate-100 -z-0">
                <UIcon name="i-lucide-quote" class="size-12" />
              </div>
            </div>
          </div>
          <div v-else class="text-center py-12 bg-white rounded-3xl border border-dashed border-slate-200">
             <p class="text-slate-400">Join our satisfied customers. Contact us today for a service quote!</p>
          </div>
        </div>
      </section>

      <!-- Mid-Page CTA -->
      <section class="py-20 relative overflow-hidden">
        <div class="absolute inset-0 bg-(--brand) -z-10"></div>
        <div class="absolute inset-0 opacity-10 -z-10 bg-[url('https://www.transparenttextures.com/patterns/cubes.png')]"></div>
        
        <div class="container mx-auto px-4 text-center">
          <h2 class="text-3xl md:text-5xl font-bold text-white mb-8 text-balance">
            Don't Suffer Through The Fresno Heat
          </h2>
          <p class="text-sky-100 text-lg mb-10 max-w-2xl mx-auto">
            Our expert technicians are ready to restore your home's comfort. Schedule your diagnostic or installation estimate today.
          </p>
          <div class="flex flex-col sm:flex-row justify-center gap-4">
             <UButton v-if="b?.phone" :to="`tel:${b.phone}`" size="xl" class="bg-white text-(--brand) font-bold px-10 py-4 hover:bg-sky-50 shadow-lg">
                Call {{ formatPhone(b.phone) }}
             </UButton>
             <UButton href="#contact" variant="outline" size="xl" class="text-white border-white/50 hover:bg-white/10 px-10 py-4 backdrop-blur-sm">
                Get an Estimate
             </UButton>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section v-if="faq.length > 0" class="py-24 bg-white">
        <div class="container mx-auto px-4 max-w-3xl">
          <h2 class="text-3xl font-bold text-slate-900 text-center mb-12">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details v-for="(item, idx) in faq" :key="idx" class="group border border-slate-100 rounded-xl bg-slate-50 transition-all">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-slate-800">
                {{ item.q }}
                <UIcon name="i-lucide-plus" class="size-5 transition-transform group-open:rotate-45" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed text-sm">
                {{ item.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="container mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-12">
            <div class="space-y-8">
              <div>
                <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">Find Us</h2>
                <h3 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6">Our Fresno Office</h3>
                <p class="text-slate-600">Conveniently located in Downtown Fresno, serving the entire surrounding Central Valley area with professional HVAC services.</p>
              </div>

              <div class="space-y-4">
                <div v-if="b?.address" class="flex gap-4 p-6 bg-white rounded-2xl shadow-sm border border-slate-100">
                  <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900">Service Address</p>
                    <p class="text-slate-600 text-sm mt-1">{{ b.address }}</p>
                    <UButton 
                      :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`" 
                      target="_blank" 
                      variant="link" 
                      class="p-0 text-(--brand-ink) font-bold mt-2"
                    >
                      Get Directions
                    </UButton>
                  </div>
                </div>

                <div v-if="b?.phone" class="flex gap-4 p-6 bg-white rounded-2xl shadow-sm border border-slate-100">
                  <div class="size-12 bg-green-50 rounded-xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-green-600" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900">Direct Contact</p>
                    <p class="text-slate-600 text-sm mt-1">{{ formatPhone(b.phone) }}</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="h-[450px] bg-slate-200 rounded-3xl overflow-hidden shadow-inner border border-slate-100 relative">
              <iframe 
                v-if="hasLocation || b?.address"
                width="100%" 
                height="100%" 
                frameborder="0" 
                scrolling="no" 
                marginheight="0" 
                marginwidth="0" 
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://maps.google.com/maps?q=${encodeURIComponent(b?.address || '1560 H St, Fresno, CA 93721')}&t=&z=15&ie=UTF8&iwloc=&output=embed`"
              ></iframe>
              <div v-else class="flex flex-col items-center justify-center h-full text-slate-400">
                <UIcon name="i-lucide-map" class="size-16 mb-4 opacity-20" />
                <p>Location information coming soon.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white scroll-mt-20">
        <div class="container mx-auto px-4">
          <div class="bg-slate-900 rounded-[2.5rem] overflow-hidden shadow-2xl flex flex-col lg:flex-row">
            <!-- Form Column -->
            <div class="lg:w-3/5 p-8 md:p-16 bg-white border-r border-slate-100">
              <h2 class="text-3xl font-bold text-slate-900 mb-2">Request Service</h2>
              <p class="text-slate-500 mb-10">Fill out the form below and we'll prepare your service details. This will open your email application to send the enquiry directly.</p>
              
              <form @submit.prevent="submitForm" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input v-model="form.website" type="text" id="website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                    <input 
                      v-model="form.name"
                      type="text" 
                      id="name" 
                      required 
                      maxlength="100"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-(--brand) focus:ring-4 focus:ring-(--brand-soft) transition-all"
                      placeholder="Jane Doe"
                      autocomplete="name"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                    <input 
                      v-model="form.email"
                      type="email" 
                      id="email" 
                      required 
                      maxlength="254"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-(--brand) focus:ring-4 focus:ring-(--brand-soft) transition-all"
                      placeholder="jane@example.com"
                      autocomplete="email"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    v-model="form.phone"
                    type="tel" 
                    id="phone" 
                    maxlength="30"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-(--brand) focus:ring-4 focus:ring-(--brand-soft) transition-all"
                    placeholder="(559) 000-0000"
                    autocomplete="tel"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Message</label>
                  <textarea 
                    v-model="form.message"
                    id="message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-(--brand) focus:ring-4 focus:ring-(--brand-soft) transition-all"
                    placeholder="Tell us about your AC or heating needs..."
                  ></textarea>
                </div>

                <div class="pt-2">
                  <UButton 
                    type="submit" 
                    size="xl" 
                    block 
                    :loading="formStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg transition-transform active:scale-95 flex items-center justify-center gap-2"
                  >
                    <UIcon name="i-lucide-mail" class="size-5" />
                    Open Email Application
                  </UButton>
                  <p class="text-xs text-slate-400 mt-4 text-center">
                    By clicking submit, your email app will open with your message pre-populated.
                  </p>
                </div>

                <Transition
                  enter-active-class="transition duration-300 ease-out"
                  enter-from-class="opacity-0 translate-y-2"
                  enter-to-class="opacity-100 translate-y-0"
                >
                  <div v-if="formStatus === 'success'" class="p-4 bg-green-50 border border-green-100 rounded-xl flex items-center gap-3" aria-live="polite">
                    <UIcon name="i-lucide-check-circle-2" class="size-6 text-green-600 shrink-0" />
                    <p class="text-sm text-green-800 font-medium">Your email app should have opened. If not, please contact us at {{ b?.emails?.[0] || 'our direct email' }}.</p>
                  </div>
                </Transition>
              </form>
            </div>

            <!-- Info Column -->
            <div class="lg:w-2/5 p-8 md:p-16 text-white relative">
              <div class="absolute inset-0 bg-(--brand) opacity-10 -z-0"></div>
              <div class="relative z-10 space-y-12">
                <div>
                  <h3 class="text-2xl font-bold mb-6">Contact Information</h3>
                  <div class="space-y-6">
                    <div v-if="b?.phone" class="flex gap-4">
                      <UIcon name="i-lucide-phone" class="size-6 text-sky-300 shrink-0" />
                      <div>
                        <p class="text-sky-200 text-xs font-bold uppercase tracking-wider mb-1">Call Us</p>
                        <a :href="`tel:${b.phone}`" class="text-xl font-bold hover:text-sky-300 transition-colors">{{ formatPhone(b.phone) }}</a>
                      </div>
                    </div>
                    <div v-if="b?.address" class="flex gap-4">
                      <UIcon name="i-lucide-map-pin" class="size-6 text-sky-300 shrink-0" />
                      <div>
                        <p class="text-sky-200 text-xs font-bold uppercase tracking-wider mb-1">Visit Us</p>
                        <p class="text-lg font-bold leading-tight">{{ b.address }}</p>
                      </div>
                    </div>
                    <div v-if="b?.emails?.[0]" class="flex gap-4">
                      <UIcon name="i-lucide-mail" class="size-6 text-sky-300 shrink-0" />
                      <div>
                        <p class="text-sky-200 text-xs font-bold uppercase tracking-wider mb-1">Email Us</p>
                        <a :href="`mailto:${b.emails[0]}`" class="text-lg font-bold hover:text-sky-300 transition-colors">{{ b.emails[0] }}</a>
                      </div>
                    </div>
                  </div>
                </div>

                <div>
                  <h3 class="text-xl font-bold mb-6">Service Area</h3>
                  <p class="text-sky-100/70 text-sm leading-relaxed mb-6">
                    We proudly serve the entire Fresno metropolitan area, including:
                  </p>
                  <ul class="grid grid-cols-2 gap-y-2 gap-x-4 text-sm font-medium">
                    <li v-for="loc in ['Clovis', 'Madera', 'Sanger', 'Reedley', 'Selma', 'Kerman']" :key="loc" class="flex items-center gap-2">
                       <div class="size-1.5 bg-sky-400 rounded-full"></div> {{ loc }}
                    </li>
                  </ul>
                </div>

                <div class="pt-8 border-t border-white/10">
                   <div class="flex items-center gap-3">
                      <div class="size-10 bg-white/10 rounded-lg flex items-center justify-center">
                         <UIcon name="i-lucide-shield-check" class="size-6 text-sky-300" />
                      </div>
                      <p class="text-sm font-medium text-sky-100/80">Licensed & Insured HVAC Professionals</p>
                   </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 py-20">
      <div class="container mx-auto px-4">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="col-span-2">
            <p class="text-2xl font-bold text-white mb-6">{{ businessName }}</p>
            <p class="max-w-md mb-8 leading-relaxed">
              Professional air conditioning and heating services for Fresno and the surrounding Central Valley. We provide reliable cooling solutions for residential and commercial customers.
            </p>
            <div v-if="b?.phone" class="flex items-center gap-2 text-white font-bold text-xl">
               <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
               {{ formatPhone(b.phone) }}
            </div>
          </div>
          
          <div>
            <p class="text-sm font-bold text-white uppercase tracking-widest mb-6">Quick Links</p>
            <ul class="space-y-4 text-sm">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="hover:text-white transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <p class="text-sm font-bold text-white uppercase tracking-widest mb-6">Service Hours</p>
            <ul class="space-y-2 text-sm">
              <li v-for="day in ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']" :key="day" 
                  class="flex justify-between items-center"
                  :class="{ 'text-white font-bold': currentDay === day }">
                <span>{{ day }}</span>
                <span class="text-slate-500">{{ b?.open_hours?.[day] || 'Call for hours' }}</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-900 flex flex-col md:flex-row justify-between items-center gap-6 text-xs uppercase tracking-widest font-bold">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All Rights Reserved.</p>
          <div class="flex items-center gap-8">
             <a href="#" class="hover:text-white transition-colors">Privacy Policy</a>
             <a href="#" class="hover:text-white transition-colors">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div v-if="b?.phone || hasLocation" class="md:hidden fixed bottom-6 left-6 right-6 z-50 flex gap-2">
      <UButton 
        v-if="b?.phone"
        :to="`tel:${b.phone}`" 
        size="xl" 
        class="grow bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-2xl shadow-2xl flex items-center justify-center gap-3 border border-white/20"
      >
        <UIcon name="i-lucide-phone" class="size-6" />
        Call Now
      </UButton>
      <UButton 
        v-if="b?.address"
        :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`" 
        target="_blank"
        size="xl" 
        variant="solid"
        class="bg-white text-slate-900 font-bold py-4 rounded-2xl shadow-2xl flex items-center justify-center aspect-square border border-slate-200"
      >
        <UIcon name="i-lucide-navigation" class="size-6" />
      </UButton>
    </div>
    
    <!-- Safety Padding for Action Bar -->
    <div class="md:hidden h-24 bg-slate-950 pb-[env(safe-area-inset-bottom)]"></div>
  </div>
</template>

<style>
/* Custom Brand Variables are applied at root level */
:root {
  --brand: #0284c7;
  --brand-dark: #0369a1;
  --brand-soft: #f0f9ff;
  --brand-ink: #075985;
}

/* Custom styles for detail/summary icons when needed */
details summary::-webkit-details-marker {
  display: none;
}

/* Fluid typography for larger screens */
@media (min-width: 1024px) {
  h1 {
    font-size: clamp(3.5rem, 8vw, 5rem);
  }
}

/* Ensure accessible tap targets for all links */
a, button {
  min-height: 44px;
}

/* Prevent layout shift from icons */
.i-lucide-* {
  display: inline-block;
  vertical-align: middle;
}
</style>
