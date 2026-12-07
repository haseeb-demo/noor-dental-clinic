<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Metadata
useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in ${b.value?.complete_address?.city || 'Karachi'}`,
  description: `Professional dental care at ${b.value?.title || 'Noor Dental Clinic'} in ${b.value?.complete_address?.city || 'Karachi'}. Expert services for your oral health.`,
  ogTitle: `${b.value?.title || 'Dental Clinic'}`,
  ogDescription: `Professional dental care in ${b.value?.complete_address?.city || 'Karachi'}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Dental Clinic'}`,
  twitterDescription: `Professional dental care in ${b.value?.complete_address?.city || 'Karachi'}.`
})

// Mandatory OG Images
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Schema
useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title,
    address: b.value?.address,
    telephone: b.value?.phone,
    geo: { latitude: b.value?.latitude, longitude: b.value?.longitude }
  })
])

// State
const isMobileMenuOpen = ref(false)
const form = reactive({ name: '', email: '', phone: '', message: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

// Helpers
const cleanString = (val: unknown) => (typeof val === 'string' ? val.trim() : '')
const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const today = ref('')
onMounted(() => {
  const d = new Date().getDay()
  today.value = days[d === 0 ? 6 : d - 1]
})

function submitForm() {
  if (!form.name || !form.email || !form.message) return
  formStatus.value = 'sending'
  const mailto = `mailto:${'info@example.com'}?subject=${encodeURIComponent('Enquiry from ' + form.name)}&body=${encodeURIComponent(`Name: ${form.name}\nEmail: ${form.email}\nPhone: ${form.phone}\n\nMessage: ${form.message}`)}`
  window.location.href = mailto
  formStatus.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-gray-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #075985;">
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <a href="#top" class="font-bold text-xl text-(--brand)">{{ b?.title }}</a>
        <div class="hidden md:flex gap-6 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>
        <UButton :to="`tel:${b?.phone}`" icon="i-lucide-phone" label="Call Now" size="sm" class="bg-(--brand)" />
      </nav>
    </header>

    <main id="top" class="scroll-mt-16">
      <section class="py-20 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 text-center">
          <h1 class="text-4xl md:text-6xl font-extrabold text-gray-900 mb-6">{{ b?.title }}</h1>
          <p class="text-lg text-gray-600 mb-8 max-w-2xl mx-auto">Providing expert dental care with a gentle touch. Your oral health is our priority.</p>
          <div class="flex gap-4 justify-center">
            <UButton to="#contact" label="Book Appointment" size="lg" class="bg-(--brand)" />
          </div>
        </div>
      </section>

      <section id="about" class="py-20 max-w-3xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-6">About Us</h2>
        <p class="text-gray-600 leading-relaxed">Located in {{ b?.complete_address?.borough || 'Karachi' }}, {{ b?.title }} provides comprehensive dental services. Our team is dedicated to delivering professional care to ensure your smile stays bright and healthy.</p>
      </section>

      <section id="reviews" class="py-20 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-10">Selected Reviews</h2>
          <div v-if="b?.user_reviews?.length" class="grid md:grid-cols-2 gap-6">
            <div v-for="rev in b.user_reviews" :key="rev.review_id" class="p-6 bg-white rounded-xl shadow-sm border border-gray-100">
              <div class="flex items-center gap-4 mb-4">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" />
                <div>
                  <p class="font-semibold">{{ rev.Name }}</p>
                  <UBadge color="orange" variant="soft">{{ rev.Rating }} Stars</UBadge>
                </div>
              </div>
              <p class="text-gray-600 text-sm leading-relaxed">{{ rev.Description }}</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12">
        <div>
          <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
          <div class="space-y-4">
            <p class="flex items-center gap-2"><UIcon name="i-lucide-map-pin" /> {{ b?.address }}</p>
            <p class="flex items-center gap-2"><UIcon name="i-lucide-phone" /> <a :href="`tel:${b?.phone}`" class="text-(--brand)">{{ b?.phone }}</a></p>
          </div>
        </div>
        <form @submit.prevent="submitForm" class="p-8 bg-white border border-gray-100 rounded-xl shadow-sm space-y-4">
          <div>
            <label class="block text-sm font-medium mb-1">Name</label>
            <input v-model="form.name" required class="w-full p-2 border rounded-md" />
          </div>
          <div>
            <label class="block text-sm font-medium mb-1">Email</label>
            <input v-model="form.email" type="email" required class="w-full p-2 border rounded-md" />
          </div>
          <div>
            <label class="block text-sm font-medium mb-1">Message</label>
            <textarea v-model="form.message" required rows="4" class="w-full p-2 border rounded-md"></textarea>
          </div>
          <input type="hidden" name="website" tabindex="-1" autocomplete="off" />
          <button type="submit" :disabled="formStatus === 'sending'" class="w-full py-2 bg-(--brand) text-white rounded-md font-medium">Send Enquiry</button>
          <p v-if="formStatus === 'success'" class="text-sm text-green-600">Your email app should have opened.</p>
        </form>
      </section>
    </main>

    <footer class="py-10 border-t text-center text-sm text-gray-500">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
    </footer>
  </div>
</template>
<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
