<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Metadata
useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`,
  description: `Professional dental services in Quaidabad Bin Qasim Town, Karachi. Providing quality dental care for your family. Contact us today.`,
  ogTitle: b.value?.title || 'Dental Clinic',
  ogDescription: 'Professional dental care in Karachi.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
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
    name: b.value?.title,
    address: b.value?.address,
    telephone: b.value?.phone,
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude,
    }
  })
])

// State & Utilities
const isMobileMenuOpen = ref(false)
const form = reactive({ name: '', email: '', phone: '', message: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function cleanString(val: unknown) { return typeof val === 'string' ? val.trim() : '' }

async function submitForm() {
  const name = cleanString(form.name)
  const email = cleanString(form.email)
  const msg = cleanString(form.message)

  if (!name || !email || !msg) return

  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${form.phone}\n\nMessage:\n${msg}`)
  
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@suranidental.com'}?subject=${subject}&body=${body}`
  status.value = 'success'
}

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Contact', href: '#contact' },
]
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #ecfeff; --brand-ink: #155e75;">
    <a href="#main" class="sr-only">Skip to content</a>
    
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="text-xl font-bold text-(--brand)">{{ b?.title || 'Dental Clinic' }}</div>
        
        <div class="hidden md:flex gap-8 items-center">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="hover:text-(--brand)">{{ link.name }}</a>
          <UButton :to="`tel:${b?.phone}`" icon="i-lucide-phone" variant="solid" color="cyan">Call Now</UButton>
        </div>

        <button class="md:hidden" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Menu" aria-expanded="false">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <main id="main">
      <section class="py-20 md:py-32 px-4 text-center">
        <h1 class="text-4xl md:text-6xl font-extrabold mb-6">{{ b?.title || 'Dental Clinic' }}</h1>
        <p class="text-xl text-gray-600 mb-10 max-w-2xl mx-auto">Providing professional and compassionate dental care in Quaidabad, Karachi.</p>
        <div class="flex gap-4 justify-center">
          <UButton :to="`tel:${b?.phone}`" variant="solid" color="cyan" size="lg">Call for Appointment</UButton>
          <UButton to="#contact" variant="outline" color="cyan" size="lg">Send Enquiry</UButton>
        </div>
      </section>

      <section id="about" class="py-20 bg-gray-50">
        <div class="max-w-4xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-8">About Our Clinic</h2>
          <p class="text-lg text-gray-600">Surani Dental Clinic provides professional dental healthcare services. We are dedicated to maintaining the oral health of our patients with care and precision.</p>
        </div>
      </section>

      <section id="contact" class="py-20 px-4">
        <div class="max-w-5xl mx-auto grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ b?.address || 'Karachi, Pakistan' }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ b?.phone || 'Not available' }}</p>
            </div>
          </div>
          
          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-xl border border-gray-100 shadow-sm">
            <div class="mb-4">
              <label class="block mb-2 font-medium">Name</label>
              <input v-model="form.name" required class="w-full p-3 border rounded-md" />
            </div>
            <div class="mb-4">
              <label class="block mb-2 font-medium">Email</label>
              <input v-model="form.email" type="email" required class="w-full p-3 border rounded-md" />
            </div>
            <div class="mb-6">
              <label class="block mb-2 font-medium">Message</label>
              <textarea v-model="form.message" required class="w-full p-3 border rounded-md h-32"></textarea>
            </div>
            <button type="submit" class="w-full bg-(--brand) text-white py-3 rounded-md hover:bg-(--brand-dark)">Open in Email App</button>
            <p v-if="status === 'success'" class="mt-4 text-sm text-green-600">Your email app should have opened.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-10 bg-gray-900 text-gray-400 text-center text-sm">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'Dental Clinic' }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 w-full p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 justify-center" variant="solid" color="cyan">Call</UButton>
      <UButton :to="`https://maps.google.com/?q=${b?.latitude},${b?.longitude}`" class="flex-1 justify-center" variant="outline" color="cyan">Directions</UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
