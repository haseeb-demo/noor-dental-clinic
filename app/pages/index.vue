<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {})

// Cleaners & helpers
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const title = computed(() => cleanString(b.value?.title) || 'Noor Dental Clinic')
const category = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const phone = computed(() => cleanString(b.value?.phone))
const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

const fullAddressObj = computed(() => b.value?.complete_address || {})
const formattedAddress = computed(() => {
  const addr = fullAddressObj.value
  const parts = [addr.street, addr.borough, addr.city, addr.postal_code, addr.country].map(cleanString).filter(Boolean)
  if (parts.length > 0) return parts.join(', ')
  return cleanString(b.value?.address) || 'Karachi, Pakistan'
})

const cityOrBorough = computed(() => {
  const addr = fullAddressObj.value
  return cleanString(addr.city) || cleanString(addr.borough) || 'Karachi'
})

const thumbnail = computed(() => cleanString(b.value?.thumbnail))
const rawImages = computed(() => safeArray<string>(b.value?.images))
const allImages = computed(() => {
  const imgs: string[] = []
  if (thumbnail.value) imgs.push(thumbnail.value)
  rawImages.value.forEach((img) => {
    const cleaned = cleanString(img)
    if (cleaned && !imgs.includes(cleaned)) imgs.push(cleaned)
  })
  return imgs
})

const reviewCount = computed(() => safeNumber(b.value?.review_count) || 0)
const reviewRating = computed(() => safeNumber(b.value?.review_rating) || 0)

const reviews = computed(() => {
  const list = safeArray<any>(b.value?.user_reviews)
  return list.filter((r) => {
    const text = cleanString(r?.text_original || r?.Description)
    return text.length > 0
  })
})

const openHours = computed(() => b.value?.open_hours || {})
const daysOfWeek = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

const currentDayName = ref('')
onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    currentDayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDayName.value = days[new Date().getDay()]
  }
})

// SEO & Meta
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const seoDescription = computed(() => {
  const desc = cleanString(b.value?.description)
  if (desc) return desc
  return `${title.value} is a professional ${category.value.toLowerCase()} located in ${cityOrBorough.value}. Providing quality dental care with reliable scheduling.`
})

useSeoMeta({
  title: computed(() => `${title.value} | ${category.value} in ${cityOrBorough.value}`),
  description: seoDescription,
  ogTitle: computed(() => `${title.value} | ${category.value}`),
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: computed(() => title.value),
  twitterDescription: seoDescription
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
  defineLocalBusiness({
    name: title.value,
    image: thumbnail.value || undefined,
    telephone: phone.value || undefined,
    address: formattedAddress.value,
    priceRange: cleanString(b.value?.price_range) || undefined,
    geo: lat.value && lng.value ? {
      latitude: lat.value,
      longitude: lng.value
    } : undefined
  }),
  defineWebPage({
    name: `${title.value} - Home`
  })
])

// Mobile Nav State
const mobileMenuOpen = ref(false)
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

// Contact Form State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'success'>('idle')

function handleFormSubmit() {
  if (form.value.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  const name = cleanString(form.value.name)
  const email = cleanString(form.value.email)
  const userPhone = cleanString(form.value.phone)
  const msg = cleanString(form.value.message)

  if (!name || !email || !msg) return

  const targetEmail = 'contact@noordental.example' // fallback or general recipient if needed, but we use mailto string builder
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${userPhone}\n\nMessage:\n${msg}`)

  window.location.href = `mailto:${targetEmail}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

// Directions URL
const directionsUrl = computed(() => {
  if (lat.value && lng.value) {
    return `https://www.google.com/maps/search/?api=1&query=${lat.value},${lng.value}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(formattedAddress.value)}`
})

// Map Iframe URL
const mapEmbedUrl = computed(() => {
  if (lat.value && lng.value) {
    return `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=15&output=embed`
  }
  return `https://maps.google.com/maps?q=${encodeURIComponent(formattedAddress.value)}&z=15&output=embed`
})

// FAQ Items
const faqs = computed(() => [
  {
    q: 'What are your operating hours?',
    a: `We are open Monday through Saturday from 8:30 PM to 11:30 PM. We are closed on Sundays.`
  },
  {
    q: 'How can I schedule an appointment?',
    a: `You can easily book an appointment by calling us directly at ${phone.value || 'our listed phone number'} or by sending an enquiry through our contact form.`
  },
  {
    q: 'Where is the clinic located?',
    a: `Our clinic is situated at ${formattedAddress.value}.`
  },
  {
    q: 'What services do you provide?',
    a: `As a specialized ${category.value.toLowerCase()}, we offer comprehensive dental care services tailored to your oral health needs.`
  }
])
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 font-sans selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    
    <!-- Skip link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-zinc-900">
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-lg shadow-xs group-hover:scale-105 transition-transform">
            {{ title.charAt(0) }}
          </div>
          <div>
            <span class="font-semibold text-lg tracking-tight block text-zinc-900">{{ title }}</span>
            <span class="text-xs text-zinc-500 font-medium block">{{ category }}</span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center gap-2 px-4 py-2 rounded-lg bg-(--brand-soft) text-(--brand-ink) font-semibold text-sm hover:bg-teal-100 transition-colors">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>{{ phone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center gap-2 px-4 py-2 rounded-lg bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) shadow-xs transition-all">
            <span>Enquire Now</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="toggleMobileMenu" 
          class="md:hidden p-2 rounded-lg text-zinc-700 hover:bg-zinc-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="closeMobileMenu" class="block px-3 py-2 rounded-md text-base font-medium text-zinc-700 hover:bg-zinc-50">About</a>
        <a href="#services" @click="closeMobileMenu" class="block px-3 py-2 rounded-md text-base font-medium text-zinc-700 hover:bg-zinc-50">Services</a>
        <a href="#hours" @click="closeMobileMenu" class="block px-3 py-2 rounded-md text-base font-medium text-zinc-700 hover:bg-zinc-50">Hours</a>
        <a href="#location" @click="closeMobileMenu" class="block px-3 py-2 rounded-md text-base font-medium text-zinc-700 hover:bg-zinc-50">Location</a>
        <a href="#reviews" @click="closeMobileMenu" class="block px-3 py-2 rounded-md text-base font-medium text-zinc-700 hover:bg-zinc-50">Reviews</a>
        <a href="#faq" @click="closeMobileMenu" class="block px-3 py-2 rounded-md text-base font-medium text-zinc-700 hover:bg-zinc-50">FAQ</a>
        <a href="#contact" @click="closeMobileMenu" class="block px-3 py-2 rounded-md text-base font-medium text-zinc-700 hover:bg-zinc-50">Contact</a>
        <div class="pt-4 flex flex-col gap-2">
          <a v-if="phone" :href="`tel:${phone}`" class="flex items-center justify-center gap-2 w-full py-2.5 rounded-lg bg-(--brand-soft) text-(--brand-ink) font-semibold text-sm">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ phone }}</span>
          </a>
          <a href="#contact" @click="closeMobileMenu" class="flex items-center justify-center gap-2 w-full py-2.5 rounded-lg bg-(--brand) text-white font-semibold text-sm">
            <span>Enquire Now</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-24 lg:pb-32 bg-gradient-to-b from-teal-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-3.5" />
                <span>Professional {{ category }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance leading-tight">
                Your Trusted Smile Partner at <span class="text-(--brand)">{{ title }}</span>
              </h1>

              <p class="text-lg text-zinc-600 text-pretty max-w-2xl leading-relaxed">
                Dedicated dental care delivered with professionalism in {{ cityOrBorough }}. We prioritize your comfort, dental health, and confident smile.
              </p>

              <!-- Ratings Badge if available -->
              <div v-if="reviewCount > 0" class="flex items-center gap-3 pt-2">
                <div class="flex items-center text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= Math.round(reviewRating) ? 'fill-current size-5' : 'text-zinc-300 size-5'" />
                </div>
                <span class="text-sm font-semibold text-zinc-800">{{ reviewRating.toFixed(1) }} / 5.0</span>
                <span class="text-sm text-zinc-500">({{ reviewCount }} verified reviews)</span>
              </div>

              <div class="flex flex-wrap items-center gap-4 pt-4">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl bg-(--brand) text-white font-semibold shadow-sm hover:bg-(--brand-dark) transition-all">
                  <span>Book Consultation</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4 ml-2" />
                </a>
                <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl border border-zinc-300 bg-white text-zinc-700 font-semibold hover:bg-zinc-50 transition-all">
                  <UIcon name="i-lucide-phone" class="size-4 mr-2 text-(--brand)" />
                  <span>Call Now</span>
                </a>
              </div>

              <!-- Quick info pills -->
              <div class="grid grid-cols-2 sm:grid-cols-3 gap-4 pt-8 border-t border-zinc-200/80 text-sm text-zinc-600">
                <div class="flex items-center gap-2">
                  <div class="size-8 rounded-lg bg-teal-100/60 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-4" />
                  </div>
                  <span class="truncate font-medium">{{ cityOrBorough }}</span>
                </div>
                <div class="flex items-center gap-2">
                  <div class="size-8 rounded-lg bg-teal-100/60 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-4" />
                  </div>
                  <span class="truncate font-medium">Evening Hours</span>
                </div>
                <div class="flex items-center gap-2 col-span-2 sm:col-span-1">
                  <div class="size-8 rounded-lg bg-teal-100/60 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check-circle-2" class="size-4" />
                  </div>
                  <span class="truncate font-medium">Expert Care</span>
                </div>
              </div>

            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 rounded-2xl bg-gradient-to-tr from-teal-200 to-teal-50 blur-lg opacity-70"></div>
                <div class="relative rounded-2xl overflow-hidden shadow-xl border border-zinc-200/80 bg-zinc-100 aspect-[4/3] lg:aspect-[1/1]">
                  <img 
                    v-if="thumbnail" 
                    :src="thumbnail" 
                    :alt="title" 
                    loading="eager" 
                    fetchpriority="high"
                    class="w-full h-full object-cover"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 bg-teal-50 text-(--brand)">
                    <UIcon name="i-lucide-stethoscope" class="size-16 mb-4" />
                    <span class="font-semibold text-lg text-center">{{ title }}</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-zinc-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <span class="text-xs font-semibold tracking-wider text-zinc-400 uppercase">Category</span>
              <p class="text-base font-bold text-zinc-900">{{ category }}</p>
            </div>
            <div class="space-y-1">
              <span class="text-xs font-semibold tracking-wider text-zinc-400 uppercase">Location</span>
              <p class="text-base font-bold text-zinc-900 truncate px-2" :title="cityOrBorough">{{ cityOrBorough }}</p>
            </div>
            <div class="space-y-1">
              <span class="text-xs font-semibold tracking-wider text-zinc-400 uppercase">Patient Rating</span>
              <p class="text-base font-bold text-zinc-900">{{ reviewRating > 0 ? `${reviewRating} / 5` : 'Verified' }}</p>
            </div>
            <div class="space-y-1">
              <span class="text-xs font-semibold tracking-wider text-zinc-400 uppercase">Availability</span>
              <p class="text-base font-bold text-zinc-900">Mon - Sat</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <span>About Our Clinic</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Committed to Exceptional Dental Health
              </h2>
              <p class="text-zinc-600 leading-relaxed text-base">
                {{ cleanString(b?.description) || `${title} provides professional dental care services tailored to maintain your oral hygiene and dental wellness. Located conveniently in ${cityOrBorough}, our practice focuses on delivering a comfortable and reliable patient experience.` }}
              </p>
              
              <div class="space-y-3 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-zinc-700 text-sm sm:text-base font-medium">Experienced professional care centered around patient comfort</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-zinc-700 text-sm sm:text-base font-medium">Convenient evening operating hours to suit your schedule</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-zinc-700 text-sm sm:text-base font-medium">Located accessibly at {{ formattedAddress }}</span>
                </div>
              </div>

              <div class="pt-4">
                <a href="#contact" class="inline-flex items-center font-semibold text-(--brand) hover:text-(--brand-dark)">
                  <span>Get in touch with us</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4 ml-1.5" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="rounded-2xl overflow-hidden shadow-md aspect-[4/3] bg-zinc-100">
                    <img v-if="allImages[0]" :src="allImages[0]" alt="Clinic view 1" loading="lazy" class="w-full h-full object-cover" @error="($event.target as HTMLElement).style.display = 'none'" />
                  </div>
                  <div class="rounded-2xl overflow-hidden shadow-md aspect-[1/1] bg-teal-900 text-white p-6 flex flex-col justify-between">
                    <UIcon name="i-lucide-heart-pulse" class="size-8" />
                    <div>
                      <span class="block text-2xl font-bold">Patient First</span>
                      <span class="text-xs text-teal-200">Quality dental attention</span>
                    </div>
                  </div>
                </div>
                <div class="space-y-4 pt-8">
                  <div class="rounded-2xl overflow-hidden shadow-md aspect-[1/1] bg-teal-50 text-(--brand) p-6 flex flex-col justify-between border border-teal-100">
                    <UIcon name="i-lucide-clock" class="size-8" />
                    <div>
                      <span class="block text-2xl font-bold">Evening Care</span>
                      <span class="text-xs text-zinc-600">Open until late</span>
                    </div>
                  </div>
                  <div class="rounded-2xl overflow-hidden shadow-md aspect-[4/3] bg-zinc-100">
                    <img v-if="allImages[1]" :src="allImages[1]" alt="Clinic view 2" loading="lazy" class="w-full h-full object-cover" @error="($event.target as HTMLElement).style.display = 'none'" />
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              <span>Our Practice</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Professional Dental Services</h2>
            <p class="text-zinc-600">Dedicated oral health solutions provided with care and clinical precision.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-zinc-200 hover:shadow-md transition-shadow space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">General Dentistry</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Routine check-ups, cleaning, preventative assessments, and maintenance for a healthy, long-lasting smile.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-zinc-200 hover:shadow-md transition-shadow space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Restorative Care</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Treatments designed to restore dental functionality, alleviate discomfort, and protect your dental structure.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-zinc-200 hover:shadow-md transition-shadow space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-shield-plus" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Patient Consultation</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Personalized consultations to discuss your dental history, address concerns, and plan appropriate treatments.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="allImages.length >= 3" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              <span>Visual Gallery</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Inside Our Practice</h2>
            <p class="text-zinc-600">Take a look at our clinical environment and facilities.</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in allImages.slice(0, 6)" :key="idx" class="rounded-2xl overflow-hidden shadow-sm bg-zinc-100 aspect-[4/3] group">
              <img :src="img" :alt="`${title} gallery image ${idx + 1}`" loading="lazy" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" @error="($event.target as HTMLElement).style.display = 'none'" />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <span>Why Patients Choose Us</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Quality Care You Can Depend On
              </h2>
              <p class="text-zinc-600 leading-relaxed text-base">
                We focus on providing attentive, patient-first dental care in a welcoming environment. Here is why patients in {{ cityOrBorough }} turn to us.
              </p>
              <div class="pt-2">
                <a href="#contact" class="inline-flex items-center px-6 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-all">
                  <span>Book Your Appointment</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="bg-white p-6 rounded-2xl border border-zinc-200 space-y-3">
                <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-clock" class="size-5" />
                </div>
                <h3 class="font-bold text-zinc-900">Evening Timings</h3>
                <p class="text-sm text-zinc-600">Open nightly from 8:30 PM to 11:30 PM to accommodate busy routines.</p>
              </div>

              <div class="bg-white p-6 rounded-2xl border border-zinc-200 space-y-3">
                <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                </div>
                <h3 class="font-bold text-zinc-900">Accessible Location</h3>
                <p class="text-sm text-zinc-600">Conveniently situated at {{ formattedAddress }}.</p>
              </div>

              <div class="bg-white p-6 rounded-2xl border border-zinc-200 space-y-3">
                <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-users" class="size-5" />
                </div>
                <h3 class="font-bold text-zinc-900">Patient-Focused</h3>
                <p class="text-sm text-zinc-600">Individual attention and dedicated care for every patient who visits.</p>
              </div>

              <div class="bg-white p-6 rounded-2xl border border-zinc-200 space-y-3">
                <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-phone-call" class="size-5" />
                </div>
                <h3 class="font-bold text-zinc-900">Direct Contact</h3>
                <p class="text-sm text-zinc-600">Easy reach via phone for immediate scheduling and inquiries.</p>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Mid-Page CTA -->
      <section class="py-20 bg-(--brand) text-white text-center">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight">Ready for a Healthier Smile?</h2>
          <p class="text-teal-100 text-lg max-w-2xl mx-auto">
            Contact us today to schedule your consultation at {{ title }}.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <a href="#contact" class="inline-flex items-center px-8 py-3.5 rounded-xl bg-white text-(--brand-ink) font-semibold hover:bg-teal-50 transition-all shadow-md">
              <span>Contact Our Clinic</span>
            </a>
            <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center px-8 py-3.5 rounded-xl border border-teal-400 bg-teal-800/40 text-white font-semibold hover:bg-teal-800/60 transition-all">
              <UIcon name="i-lucide-phone" class="size-4 mr-2" />
              <span>Call {{ phone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              <span>Patient Feedback</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Selected Reviews</h2>
            <p class="text-zinc-600">Read what patients have to say about their experience with us.</p>
          </div>

          <div v-if="reviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div v-for="(rev, idx) in reviews" :key="idx" class="bg-zinc-50 border border-zinc-200/80 p-8 rounded-2xl flex flex-col justify-between space-y-4 shadow-xs">
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= (rev.Rating || 5) ? 'fill-current size-4' : 'text-zinc-300 size-4'" />
                  </div>
                  <span class="text-xs text-zinc-400 font-medium">{{ cleanString(rev.When) }}</span>
                </div>
                <p class="text-zinc-700 italic text-sm sm:text-base leading-relaxed">
                  "{{ cleanString(rev.text_original || rev.Description) }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-zinc-200/60">
                <div class="size-10 rounded-full bg-teal-100 text-(--brand) font-bold flex items-center justify-center shrink-0 overflow-hidden">
                  <img v-if="rev.ProfilePicture" :src="rev.ProfilePicture" :alt="rev.Name" class="w-full h-full object-cover" @error="($event.target as HTMLElement).style.display = 'none'" />
                  <span v-else>{{ (rev.Name || 'P').charAt(0) }}</span>
                </div>
                <div>
                  <span class="font-semibold text-zinc-900 text-sm block">{{ cleanString(rev.Name) || 'Verified Patient' }}</span>
                  <span class="text-xs text-zinc-500">Google Review</span>
                </div>
              </div>
            </div>
          </div>

          <div v-else class="text-center py-12 text-zinc-500">
            <p>No written reviews available at the moment.</p>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              <span>Operating Schedule</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Opening Hours</h2>
            <p class="text-zinc-600">Plan your visit according to our weekly schedule.</p>
          </div>

          <div class="bg-white rounded-2xl border border-zinc-200 shadow-xs overflow-hidden">
            <div class="divide-y divide-zinc-200">
              <div 
                v-for="day in daysOfWeek" 
                :key="day" 
                class="px-6 py-4 flex items-center justify-between text-sm sm:text-base"
                :class="{ 'bg-teal-50/50 font-semibold text-(--brand-ink)': currentDayName === day }"
              >
                <div class="flex items-center gap-3">
                  <span class="text-zinc-900 font-medium">{{ day }}</span>
                  <span v-if="currentDayName === day" class="text-xs px-2 py-0.5 rounded-full bg-teal-100 text-(--brand) font-bold">Today</span>
                </div>
                <div class="text-zinc-600 font-medium">
                  <template v-if="openHours[day] && Array.isArray(openHours[day]) && openHours[day].length > 0">
                    {{ openHours[day].join(', ') }}
                  </template>
                  <template v-else>
                    <span class="text-zinc-400">Closed</span>
                  </template>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <span>Find Us</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Visit Our Location</h2>
              <p class="text-zinc-600 leading-relaxed text-base">
                We are conveniently located in {{ cityOrBorough }}. Drop by or contact us for directions.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="font-semibold text-zinc-900 block text-sm">Address</span>
                    <span class="text-zinc-600 text-sm">{{ formattedAddress }}</span>
                  </div>
                </div>

                <div v-if="phone" class="flex items-start gap-3">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="font-semibold text-zinc-900 block text-sm">Phone</span>
                    <a :href="`tel:${phone}`" class="text-(--brand) hover:underline text-sm font-medium">{{ phone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-all">
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden shadow-md border border-zinc-200 aspect-[16/10] bg-zinc-100">
                <iframe 
                  :src="mapEmbedUrl" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="false" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Location Map"
                ></iframe>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              <span>Got Questions?</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Frequently Asked Questions</h2>
            <p class="text-zinc-600">Find reliable answers regarding our practice and services.</p>
          </div>

          <div class="space-y-4">
            <details v-for="(faq, idx) in faqs" :key="idx" class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs open:ring-2 open:ring-(--brand)/20 transition-all">
              <summary class="flex items-center justify-between font-semibold text-zinc-900 cursor-pointer list-none text-base sm:text-lg">
                <span>{{ faq.q }}</span>
                <span class="transition-transform group-open:rotate-180 text-zinc-400">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-zinc-600 text-sm sm:text-base leading-relaxed">
                {{ faq.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact & Contact Form Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <span>Get in Touch</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Contact Us</h2>
              <p class="text-zinc-600 leading-relaxed text-base">
                Have questions or want to schedule an appointment? Reach out to us directly or send us a message using the form.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="phone" class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-zinc-500 font-medium block">Phone</span>
                    <a :href="`tel:${phone}`" class="text-zinc-900 font-semibold hover:text-(--brand)">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-zinc-500 font-medium block">Address</span>
                    <span class="text-zinc-900 font-semibold text-sm">{{ formattedAddress }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7 bg-zinc-50 p-8 rounded-2xl border border-zinc-200/80 shadow-xs">
              <div v-if="formStatus === 'success'" class="space-y-4 py-8 text-center" aria-live="polite">
                <div class="size-12 rounded-full bg-teal-100 text-(--brand) mx-auto flex items-center justify-center">
                  <UIcon name="i-lucide-check" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900">Ready to Send</h3>
                <p class="text-zinc-600 text-sm max-w-md mx-auto leading-relaxed">
                  Your email application should have opened with your message ready. If it did not, you can call us directly at <a v-if="phone" :href="`tel:${phone}`" class="font-semibold text-(--brand) underline">{{ phone }}</a>.
                </p>
                <button @click="formStatus = 'idle'" class="mt-4 px-6 py-2.5 rounded-xl bg-(--brand) text-white text-sm font-semibold hover:bg-(--brand-dark)">
                  Send Another Message
                </button>
              </div>

              <form v-else @submit.prevent="handleFormSubmit" class="space-y-4">
                <h3 class="text-xl font-bold text-zinc-900 mb-2">Send Us a Message</h3>

                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-hp">Website</label>
                  <input type="text" id="website-hp" v-model="form.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div class="space-y-1.5">
                    <label for="contact-name" class="block text-xs font-semibold text-zinc-700 uppercase">Your Name <span class="text-red-500">*</span></label>
                    <input 
                      id="contact-name" 
                      type="text" 
                      v-model="form.name" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      placeholder="John Doe" 
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    />
                  </div>

                  <div class="space-y-1.5">
                    <label for="contact-email" class="block text-xs font-semibold text-zinc-700 uppercase">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      id="contact-email" 
                      type="email" 
                      v-model="form.email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      placeholder="john@example.com" 
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    />
                  </div>
                </div>

                <div class="space-y-1.5">
                  <label for="contact-phone" class="block text-xs font-semibold text-zinc-700 uppercase">Phone Number (Optional)</label>
                  <input 
                    id="contact-phone" 
                    type="tel" 
                    v-model="form.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 300 0000000" 
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                  />
                </div>

                <div class="space-y-1.5">
                  <label for="contact-message" class="block text-xs font-semibold text-zinc-700 uppercase">Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="contact-message" 
                    v-model="form.message" 
                    required 
                    maxlength="2000"
                    rows="4" 
                    placeholder="How can we help you?" 
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                  ></textarea>
                </div>

                <div class="pt-2">
                  <button type="submit" class="w-full h-12 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) shadow-xs transition-all flex items-center justify-center gap-2">
                    <span>Send Message</span>
                    <UIcon name="i-lucide-send" class="size-4" />
                  </button>
                  <p class="text-xs text-zinc-500 text-center mt-3">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 mb-12">
          <div class="space-y-4 md:col-span-2">
            <span class="text-white font-bold text-lg block">{{ title }}</span>
            <p class="text-sm text-zinc-400 max-w-sm leading-relaxed">
              Professional {{ category.toLowerCase() }} dedicated to delivering quality care and patient satisfaction in {{ cityOrBorough }}.
            </p>
          </div>

          <div class="space-y-3">
            <span class="text-white font-semibold text-sm block">Quick Links</span>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <span class="text-white font-semibold text-sm block">Contact</span>
            <ul class="space-y-2 text-sm">
              <li v-if="phone"><a :href="`tel:${phone}`" class="hover:text-white transition-colors">{{ phone }}</a></li>
              <li class="text-zinc-400 text-xs leading-relaxed">{{ formattedAddress }}</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a href="#about" class="hover:text-zinc-400">Privacy Policy</a>
            <a href="#contact" class="hover:text-zinc-400">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 px-4 py-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3 shadow-lg">
      <a v-if="phone" :href="`tel:${phone}`" class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) font-semibold text-sm">
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call</span>
      </a>
      <a href="#contact" class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm shadow-xs">
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Enquire</span>
      </a>
    </div>

  </div>
</template>
