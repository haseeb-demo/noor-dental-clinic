<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// Normalization Helpers
const cleanString = (value: unknown): string => typeof value === 'string' ? value.trim().replace(/\s+/g, ' ') : ''
const safeArray = <T = unknown>(value: unknown): T[] => Array.isArray(value) ? value as T[] : []
const safeNumber = (value: unknown): number | null => {
  const n = Number(value); return Number.isFinite(n) ? n : null
}

const businessName = computed(() => cleanString(b.value?.title) || 'Noor Dental Clinic')
const businessAddress = computed(() => cleanString(b.value?.address))
const businessPhone = computed(() => cleanString(b.value?.phone))

// SEO & Schema
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: `${businessName.value} | Dental Clinic in Karachi`
})

useSeoMeta({
  title: `${businessName.value} | Dental Clinic in Karachi`,
  description: 'Expert dental care in Karachi. Services include root canals, wisdom tooth removal, and cosmetic treatments. Professional, painless, and hygiene-focused care.',
  ogTitle: `${businessName.value} | Dental Clinic in Karachi`,
  ogDescription: 'Expert dental care in Karachi. Services include root canals, wisdom tooth removal, and cosmetic treatments. Professional, painless, and hygiene-focused care.',
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Mobile Menu
const isMenuOpen = ref(false)

// Contact Form State
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success'>('idle')

const submitForm = () => {
  if (form.value.website) return // Honeypot
  status.value = 'sending'
  const mailto = `mailto:${'info@noordentalclinic.example'}?subject=${encodeURIComponent(`Enquiry from ${form.value.name}`)}&body=${encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)}`
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #0891b2; --brand-dark: #075985; --brand-soft: #e0f2fe; --brand-ink: #075985;">
    
    <header class="sticky top-0 z-50 border-b border-gray-100 bg-white/80 backdrop-blur-md">
      <nav class="mx-auto flex max-w-7xl items-center justify-between p-4" aria-label="Global">
        <a href="#hero" class="text-xl font-bold text-(--brand-ink)">{{ businessName }}</a>
        <div class="hidden md:flex gap-6 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>
        <UButton to="tel:+922134693527" icon="i-lucide-phone" size="sm" class="bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
      </nav>
    </header>

    <main>
      <section id="hero" class="relative overflow-hidden py-20 px-4 text-center">
        <h1 class="text-4xl md:text-6xl font-extrabold tracking-tight mb-6 text-balance">Professional Dental Care in Karachi</h1>
        <p class="text-lg text-gray-600 mb-8 max-w-2xl mx-auto">Experience painless, professional dentistry with our expert team. From routine scaling to complex surgeries, your smile is in safe hands.</p>
        <div class="flex gap-4 justify-center">
          <UButton href="#contact" size="lg" class="bg-(--brand)">Book Appointment</UButton>
          <UButton href="#reviews" variant="soft" color="gray" size="lg">Read Reviews</UButton>
        </div>
      </section>

      <section id="about" class="py-16 px-4 bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto">
          <h2 class="text-3xl font-bold mb-6">Why Choose Us</h2>
          <p class="text-gray-700 leading-relaxed">Noor Dental Clinic is dedicated to providing high-quality, hygienic, and painless dental services. Our team of experienced professionals, including Dr. Ali Hussain, specializes in root canals, extractions, aligners, and bridges. We prioritize patient comfort and safety in every procedure.</p>
        </div>
      </section>

      <section id="reviews" class="py-16 px-4 max-w-7xl mx-auto">
        <h2 class="text-3xl font-bold mb-8">Selected Reviews</h2>
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
          <div v-for="rev in safeArray(b?.user_reviews).slice(0, 3)" :key="rev.review_id" class="p-6 border border-gray-100 rounded-xl shadow-sm">
            <div class="flex items-center gap-4 mb-4">
              <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="sm" />
              <div>
                <p class="font-bold text-sm">{{ rev.Name }}</p>
                <div class="flex text-yellow-400 text-xs">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= rev.Rating ? 'fill-current' : 'text-gray-200'" />
                </div>
              </div>
            </div>
            <p class="text-gray-600 text-sm italic line-clamp-4">{{ rev.text_original || rev.Description }}</p>
          </div>
        </div>
      </section>

      <section id="contact" class="py-16 px-4 bg-gray-50">
        <div class="max-w-5xl mx-auto grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get In Touch</h2>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> {{ businessAddress }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ businessPhone }}</p>
            </div>
          </div>
          
          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100">
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="form.name" required class="w-full p-2 border border-gray-200 rounded-md" />
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="form.email" type="email" required class="w-full p-2 border border-gray-200 rounded-md" />
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="form.message" required class="w-full p-2 border border-gray-200 rounded-md min-h-[100px]"></textarea>
            </div>
            <input v-model="form.website" type="text" tabindex="-1" class="hidden" aria-hidden="true" />
            <UButton type="submit" size="lg" class="w-full bg-(--brand)">Send Message</UButton>
            <p class="text-xs text-gray-500 mt-4 text-center">This form opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-8 text-center text-sm text-gray-500 border-t border-gray-100">
      &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t border-gray-100 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton to="tel:+922134693527" icon="i-lucide-phone" class="grow bg-(--brand)">Call</UButton>
      <UButton href="#contact" icon="i-lucide-message-circle" class="grow bg-(--brand)">Enquire</UButton>
    </div>
  </div>
</template>

<style scoped>
html { scroll-behavior: smooth; }
</style>
