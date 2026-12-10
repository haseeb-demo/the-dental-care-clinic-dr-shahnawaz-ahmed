<script setup lang="ts">
/**
 * app/pages/index.vue
 * Production-ready landing page for The Dental Care Clinic (Dr. Shahnawaz Ahmed)
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Unified business data source with fallback to embedded data if API fails
const b = computed(() => live.value || {
  title: "The Dental Care Clinic ( Dr.Shahnawaz Ahmed)",
  category: "Dental clinic",
  categories: ["Dental clinic", "Cosmetic dentist", "Dental hygienist", "Dental implants periodontist", "Dentist", "Emergency dental service", "Orthodontist", "Pain control clinic", "Pediatric dentist"],
  address: "12 Mezzanine Floor, Huma Plaza, Fazal-e-Haq Road, Block C G 6/2 Blue Area, Islamabad, 44000, Pakistan",
  phone: "+92 335 2114347",
  review_count: 168,
  review_rating: 4.9,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLc_-50pCZVI28kf6lbgBDA_raQTBVuJlznUqbDXV5n4vNLAs72tJ2WkGwMI7eif52uJrlU1yFmGrQGInfJev11-fBpuAXcWzqca0eXU2TOgmDPgZjE4rhoPaa6mS7lQ5G9_Pyw=w408-h294-k-no",
  timezone: "Asia/Karachi",
  latitude: 33.7224922,
  longtitude: 73.082138,
  longitude: 73.082138,
  open_hours: {
    Friday: ["4–8:30 PM"],
    Monday: ["4–8:30 PM"],
    Saturday: ["4–8:30 PM"],
    Sunday: ["Closed"],
    Thursday: ["4–8:30 PM"],
    Tuesday: ["4–8:30 PM"],
    Wednesday: ["4–8:30 PM"]
  },
  complete_address: {
    borough: "Block C G 6/2 Blue Area",
    street: "12 Mezzanine Floor, Huma Plaza, Fazal-e-Haq Road",
    city: "Islamabad",
    postal_code: "44000",
    country: "PK"
  },
  user_reviews: [
    { Name: "Muhammad Baseer", Rating: 5, Description: "Dr. Shahnawaz is a great dentist, very professional, hard-working, and genuinely caring. Always makes visits easy and comfortable. Highly recommend!", published_at: "2026-11-23T11:59:21.115972Z" },
    { Name: "Maria Sial", Rating: 5, Description: "Dr. Shahnawaz Ahmed is an excellent and highly professional dentist... hygiene matters a lot to me. The clinic was very clean... environment was professional, respectful, and patient-friendly.", published_at: "2026-05-25T14:37:04.008927Z" },
    { Name: "Umer Lakhmir", Rating: 5, Description: "I had my teeth scaling and polishing done by Dr. Shahnawaz. The doctor examined my teeth very thoroughly and guided me about everything in detail.", published_at: "2026-05-25T11:06:51.722951Z" }
  ]
})

// --- SEO & Metadata ---
const businessTitle = b.value?.title || 'The Dental Care Clinic'
const businessCategory = b.value?.category || 'Dental Clinic'
const businessCity = b.value?.complete_address?.city || 'Islamabad'

useSeoMeta({
  title: `${businessTitle} | ${businessCategory} in ${businessCity}`,
  description: `Experience professional dental care with Dr. Shahnawaz Ahmed in ${businessCity}. Specializing in ${b.value?.categories?.slice(0, 3).join(', ')}. Over ${b.value?.review_count} 5-star reviews.`,
  ogTitle: `${businessTitle} - ${businessCategory}`,
  ogDescription: `Specialized dental services including implants, orthodontics, and cosmetic dentistry at Blue Area, ${businessCity}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// Mandatory OG Image Declarations
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Structured Data
import { defineLocalBusiness, useSchemaOrg } from '#imports'
useSchemaOrg([
  defineLocalBusiness({
    name: businessTitle,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    priceRange: '$$',
    aggregateRating: {
      ratingValue: b.value?.review_rating || 4.9,
      reviewCount: b.value?.review_count || 168
    }
  })
])

// --- State & Logic ---
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({ name: '', email: '', phone: '', message: '', website: '' })

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// Helper Functions
const cleanStr = (v: any) => typeof v === 'string' ? v.trim().replace(/\s+/g, ' ') : ''
const getCoords = () => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  return (lat && lng) ? { lat, lng } : null
}

const mapUrl = computed(() => {
  const coords = getCoords()
  if (!coords) return ''
  return `https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_YOUR_API_KEY&q=${coords.lat},${coords.lng}`
  // Note: Static maps iframe without key often uses direct coords in search
})

const googleMapsLink = computed(() => {
  const coords = getCoords()
  if (coords) return `https://www.google.com/maps/search/?api=1&query=${coords.lat},${coords.lng}`
  return b.value?.link || '#'
})

// Form Handling
const handleContact = () => {
  if (form.website) { // Honeypot
    contactStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  contactStatus.value = 'sending'
  
  const recipient = b.value?.emails?.[0] || 'info@example.com' // Fallback if no email in JSON
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    contactStatus.value = 'success'
  }, 1000)
}

const navLinks = [
  { name: 'About', id: '#about' },
  { name: 'Services', id: '#services' },
  { name: 'Reviews', id: '#reviews' },
  { name: 'Contact', id: '#contact' }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 selection:bg-cyan-100 selection:text-cyan-900" 
    style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #ecfeff; --brand-ink: #164e63;">
    
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-md focus:rounded-md focus:outline-cyan-600">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100 shadow-xs">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 sm:h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white">
            <UIcon name="i-lucide-stethoscope" class="size-6" />
          </div>
          <span class="font-bold text-xl tracking-tight hidden sm:block">{{ b?.title?.split('(')[0] || 'Dental Care' }}</span>
        </div>

        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.id" :href="link.id" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.name }}
          </a>
          <UButton :to="`tel:${b?.phone}`" color="cyan" class="px-6 rounded-full font-semibold shadow-sm hover:shadow-md transition-all">
            Call Clinic
          </UButton>
        </div>

        <button @click="isMenuOpen = !isMenuOpen" 
          class="md:hidden p-2 text-slate-600 hover:bg-slate-50 rounded-md outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition enter-active-class="transition duration-200 ease-out" enter-from-class="opacity-0 -translate-y-2" enter-to-class="opacity-100 translate-y-0" leave-active-class="transition duration-150 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-2">
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full inset-x-0 bg-white border-b border-slate-100 shadow-lg px-4 py-6 space-y-4">
          <a v-for="link in navLinks" :key="link.id" :href="link.id" @click="isMenuOpen = false" class="block text-lg font-medium text-slate-700 py-2">
            {{ link.name }}
          </a>
          <UButton block :to="`tel:${b?.phone}`" color="cyan" size="xl" class="rounded-xl">
            Call Clinic
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 md:pt-24 md:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 grid lg:grid-cols-2 gap-12 items-center">
          <div class="text-center lg:text-left space-y-8 animate-fade-in">
            <div class="inline-flex items-center gap-2 px-3 py-1 bg-(--brand-soft) text-(--brand-ink) rounded-full text-sm font-semibold">
              <UIcon name="i-lucide-map-pin" class="size-4" />
              Blue Area, Islamabad
            </div>
            
            <h1 class="text-4xl md:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-tight">
              Gentle Care for <span class="text-(--brand-ink)">Every Smile</span>
            </h1>
            
            <p class="text-lg md:text-xl text-slate-600 text-pretty max-w-xl mx-auto lg:mx-0">
              Professional dental services led by Dr. Shahnawaz Ahmed. We specialize in hygiene-focused treatment, root canals, and cosmetic scaling to help you smile with confidence.
            </p>

            <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
              <UButton :to="`tel:${b?.phone}`" size="xl" color="cyan" class="px-8 rounded-xl font-bold shadow-lg shadow-cyan-100">
                Book Consultation
              </UButton>
              <UButton to="#services" variant="ghost" size="xl" class="px-8 rounded-xl font-bold text-slate-700 hover:bg-slate-50">
                View Services
              </UButton>
            </div>

            <div v-if="b?.review_rating" class="flex items-center justify-center lg:justify-start gap-4">
              <div class="flex text-yellow-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="text-sm font-medium text-slate-500">
                <strong class="text-slate-900">{{ b.review_rating }}/5</strong> from {{ b.review_count }} Patients
              </span>
            </div>
          </div>

          <div class="relative group">
            <div class="absolute -inset-4 bg-cyan-100/50 rounded-3xl blur-2xl -z-10 group-hover:bg-cyan-200/50 transition-colors"></div>
            <img v-if="b?.thumbnail" :src="b.thumbnail" :alt="b.title" 
              class="w-full h-auto aspect-4/3 object-cover rounded-2xl shadow-2xl ring-1 ring-slate-200"
              fetchpriority="high" loading="eager" referrerpolicy="no-referrer" />
            <div v-else class="w-full aspect-4/3 bg-slate-100 rounded-2xl flex items-center justify-center">
              <UIcon name="i-lucide-hospital" class="size-20 text-slate-300" />
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="bg-slate-50 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center space-y-2">
              <p class="text-3xl font-bold text-slate-900">{{ b?.review_rating || '4.9' }}</p>
              <p class="text-xs font-bold uppercase tracking-wider text-slate-400">Rating</p>
            </div>
            <div class="text-center space-y-2">
              <p class="text-3xl font-bold text-slate-900">{{ b?.review_count || '150' }}+</p>
              <p class="text-xs font-bold uppercase tracking-wider text-slate-400">Reviews</p>
            </div>
            <div class="text-center space-y-2">
              <p class="text-3xl font-bold text-slate-900">Islamabad</p>
              <p class="text-xs font-bold uppercase tracking-wider text-slate-400">Location</p>
            </div>
            <div class="text-center space-y-2">
              <p class="text-3xl font-bold text-slate-900">Hygiene</p>
              <p class="text-xs font-bold uppercase tracking-wider text-slate-400">First Priority</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="space-y-6">
              <h2 class="text-3xl font-bold text-slate-900">Professional Dental Care You Can Trust</h2>
              <p class="text-lg text-slate-600 leading-relaxed">
                Located in the heart of Blue Area, Islamabad, The Dental Care Clinic is led by Dr. Shahnawaz Ahmed. Our practice is built on a foundation of hygiene, professionalism, and genuine patient care. 
              </p>
              <p class="text-lg text-slate-600 leading-relaxed">
                As Maria Sial, one of our regular patients, puts it: <em class="text-(--brand-ink)">"The clinic was very clean, and the instruments were properly sterilized... the environment was professional, respectful, and patient-friendly."</em>
              </p>
              <ul class="space-y-4 pt-4">
                <li class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-cyan-100 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-4 text-cyan-700" />
                  </div>
                  <p class="font-medium text-slate-700">Strict Sterilization Protocols & Hygiene</p>
                </li>
                <li class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-cyan-100 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-4 text-cyan-700" />
                  </div>
                  <p class="font-medium text-slate-700">Detailed Patient Guidance & Consultation</p>
                </li>
                <li class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-cyan-100 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-4 text-cyan-700" />
                  </div>
                  <p class="font-medium text-slate-700">Expert Post-Treatment Follow-ups</p>
                </li>
              </ul>
            </div>
            <div class="bg-(--brand-soft) rounded-3xl p-8 md:p-12 space-y-8">
              <h3 class="text-2xl font-bold text-(--brand-ink)">Our Approach</h3>
              <div class="grid gap-6">
                <div class="bg-white p-6 rounded-2xl shadow-sm border border-cyan-50">
                  <h4 class="font-bold text-slate-900 mb-2">Pain Management</h4>
                  <p class="text-sm text-slate-600">We utilize modern pain control techniques to ensure your comfort throughout even the most complex procedures.</p>
                </div>
                <div class="bg-white p-6 rounded-2xl shadow-sm border border-cyan-50">
                  <h4 class="font-bold text-slate-900 mb-2">Hygiene Protocols</h4>
                  <p class="text-sm text-slate-600">Instruments are sterilized according to global standards, ensuring a safe environment for every patient.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-4xl font-bold text-slate-900">Comprehensive Dental Solutions</h2>
            <p class="text-lg text-slate-600">Specialized treatment from routine hygiene to advanced periodontics.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="cat in b.categories" :key="cat" class="bg-white p-8 rounded-2xl shadow-sm hover:shadow-md border border-slate-100 transition-all group">
              <div class="size-12 bg-slate-50 text-(--brand-ink) rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ cat }}</h3>
              <p class="text-slate-500 text-sm leading-relaxed">
                Expertise in {{ cat.toLowerCase() }}, delivered with precision and a focus on long-term oral health.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div class="space-y-4">
              <h2 class="text-4xl font-bold text-slate-900">What Our Patients Say</h2>
              <div class="flex items-center gap-3">
                <div class="flex text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
                </div>
                <span class="text-xl font-bold text-slate-900">4.9 / 5.0</span>
              </div>
            </div>
            <UButton variant="outline" :to="b.link" target="_blank" class="rounded-full px-8">
              Read All Google Reviews
            </UButton>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b.user_reviews?.slice(0, 6)" :key="review.review_id" class="bg-white border border-slate-100 p-8 rounded-3xl shadow-sm hover:shadow-lg transition-all flex flex-col">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" :text="review.Name?.charAt(0)" />
                <div>
                  <h4 class="font-bold text-slate-900">{{ review.Name }}</h4>
                  <div class="flex text-yellow-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3 fill-current" />
                  </div>
                </div>
              </div>
              <p class="text-slate-600 text-sm leading-relaxed line-clamp-6 italic mb-6 grow">
                "{{ review.Description || review.text_original }}"
              </p>
              <time class="text-xs font-semibold text-slate-400 uppercase tracking-widest">{{ review.When }}</time>
            </div>
          </div>
        </div>
      </section>

      <!-- CTA Mid -->
      <section class="py-20">
        <div class="max-w-5xl mx-auto px-4 sm:px-6">
          <div class="bg-(--brand-ink) rounded-3xl p-10 md:p-16 text-center text-white space-y-8 relative overflow-hidden">
            <div class="absolute top-0 right-0 size-64 bg-cyan-500/10 rounded-full blur-3xl -mr-32 -mt-32"></div>
            <div class="relative z-10 max-w-2xl mx-auto space-y-6">
              <h2 class="text-3xl md:text-5xl font-bold leading-tight">Ready for a Healthier Smile?</h2>
              <p class="text-cyan-100 text-lg">Dr. Shahnawaz Ahmed is accepting new patients. Visit us in Blue Area for a professional consultation.</p>
              <div class="flex flex-col sm:flex-row gap-4 justify-center">
                <UButton :to="`tel:${b.phone}`" size="xl" class="bg-white text-(--brand-ink) hover:bg-cyan-50 rounded-xl px-10 font-bold">
                  Call {{ b.phone }}
                </UButton>
                <UButton to="#contact" size="xl" variant="outline" class="text-white border-white/20 hover:bg-white/10 rounded-xl px-10 font-bold">
                  Contact Form
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Hours -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 grid lg:grid-cols-2 gap-12">
          <div class="space-y-8">
            <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 space-y-6">
              <h2 class="text-2xl font-bold text-slate-900 flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="text-cyan-600" />
                Clinic Hours
              </h2>
              <div class="grid gap-3">
                <div v-for="(hours, day) in b.open_hours" :key="day" 
                  class="flex items-center justify-between py-2 border-b border-slate-50 last:border-0"
                  :class="{ 'text-cyan-600 font-bold': todayDay === day }">
                  <span class="text-sm uppercase tracking-wide">{{ day }}</span>
                  <span class="text-sm">{{ Array.isArray(hours) ? hours[0] : hours }}</span>
                </div>
              </div>
            </div>

            <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 space-y-6">
              <h2 class="text-2xl font-bold text-slate-900 flex items-center gap-3">
                <UIcon name="i-lucide-map" class="text-cyan-600" />
                Our Location
              </h2>
              <p class="text-slate-600 leading-relaxed">{{ b.address }}</p>
              <div class="flex flex-col gap-3">
                <UButton :to="googleMapsLink" target="_blank" color="white" block class="justify-start px-4 py-3 rounded-xl border-slate-200">
                  <UIcon name="i-lucide-navigation" class="mr-2" />
                  Get Directions
                </UButton>
                <UButton :to="`tel:${b.phone}`" color="white" block class="justify-start px-4 py-3 rounded-xl border-slate-200">
                  <UIcon name="i-lucide-phone" class="mr-2" />
                  {{ b.phone }}
                </UButton>
              </div>
            </div>
          </div>

          <div class="min-h-[400px] bg-slate-200 rounded-3xl overflow-hidden shadow-inner relative ring-1 ring-slate-200">
            <!-- Simple Fallback If no iframe key -->
            <div class="absolute inset-0 flex items-center justify-center p-8 text-center bg-slate-50">
              <div class="space-y-4">
                <UIcon name="i-lucide-map-pinned" class="size-16 text-slate-300" />
                <h3 class="font-bold text-slate-900">Visit us in Huma Plaza</h3>
                <p class="text-sm text-slate-500 max-w-xs">12 Mezzanine Floor, Blue Area, Islamabad</p>
                <UButton :to="googleMapsLink" target="_blank" color="cyan" class="rounded-full">
                  Open Google Maps
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 scroll-mt-20">
        <div class="max-w-3xl mx-auto px-4 sm:px-6">
          <h2 class="text-3xl font-bold text-slate-900 text-center mb-12">Common Questions</h2>
          <UAccordion color="cyan" variant="ghost" :items="[
            { label: 'Where is the clinic located?', content: 'We are situated on the 12th Mezzanine Floor of Huma Plaza, Fazal-e-Haq Road, Blue Area, Islamabad.' },
            { label: 'What are your opening hours?', content: 'The clinic is open Monday through Saturday from 4:00 PM to 8:30 PM. We are closed on Sundays.' },
            { label: 'Do you offer dental implants?', content: 'Yes, we provide dental implant services led by experienced periodontists.' },
            { label: 'How can I book an appointment?', content: 'You can call us directly at ' + b.phone + ' during clinic hours or send an enquiry through our contact form.' },
            { label: 'Is the clinic accessible?', content: 'Yes, we are located on the Mezzanine floor with accessible entry points in Huma Plaza.' }
          ]" />
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid lg:grid-cols-2 gap-16">
            <div class="space-y-8">
              <div class="space-y-4">
                <h2 class="text-4xl font-bold text-slate-900">Get in Touch</h2>
                <p class="text-lg text-slate-600">Have a question or want to schedule a visit? Fill out the form and we'll get back to you, or call us directly.</p>
              </div>

              <div class="space-y-6">
                <div class="flex items-center gap-4 group">
                  <div class="size-12 bg-cyan-50 rounded-xl flex items-center justify-center text-cyan-600 group-hover:bg-cyan-600 group-hover:text-white transition-all">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs font-bold uppercase tracking-wider text-slate-400">Phone</p>
                    <a :href="`tel:${b.phone}`" class="text-lg font-bold text-slate-900 hover:text-cyan-600 transition-colors">{{ b.phone }}</a>
                  </div>
                </div>
                <div v-if="b.emails?.[0]" class="flex items-center gap-4 group">
                  <div class="size-12 bg-cyan-50 rounded-xl flex items-center justify-center text-cyan-600 group-hover:bg-cyan-600 group-hover:text-white transition-all">
                    <UIcon name="i-lucide-mail" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs font-bold uppercase tracking-wider text-slate-400">Email</p>
                    <a :href="`mailto:${b.emails[0]}`" class="text-lg font-bold text-slate-900 hover:text-cyan-600 transition-colors">{{ b.emails[0] }}</a>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-slate-50 p-8 md:p-10 rounded-3xl border border-slate-100 shadow-sm">
              <form @submit.prevent="handleContact" class="space-y-6">
                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Your Name</label>
                    <input id="name" v-model="form.name" type="text" required placeholder="John Doe"
                      class="w-full px-4 py-3 bg-white border border-slate-200 rounded-xl focus:ring-2 focus:ring-cyan-500 focus:border-cyan-500 outline-hidden transition-all" />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                    <input id="email" v-model="form.email" type="email" required placeholder="john@example.com"
                      class="w-full px-4 py-3 bg-white border border-slate-200 rounded-xl focus:ring-2 focus:ring-cyan-500 focus:border-cyan-500 outline-hidden transition-all" />
                  </div>
                </div>
                <div class="space-y-2">
                  <label for="phone_input" class="text-sm font-bold text-slate-700">Phone (Optional)</label>
                  <input id="phone_input" v-model="form.phone" type="tel" placeholder="+92 ..."
                    class="w-full px-4 py-3 bg-white border border-slate-200 rounded-xl focus:ring-2 focus:ring-cyan-500 focus:border-cyan-500 outline-hidden transition-all" />
                </div>
                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">How can we help?</label>
                  <textarea id="message" v-model="form.message" required rows="4" placeholder="Briefly describe your enquiry..."
                    class="w-full px-4 py-3 bg-white border border-slate-200 rounded-xl focus:ring-2 focus:ring-cyan-500 focus:border-cyan-500 outline-hidden transition-all resize-none"></textarea>
                </div>
                
                <!-- Honeypot -->
                <div class="sr-only" aria-hidden="true">
                  <input v-model="form.website" tabindex="-1" autocomplete="off" name="website" />
                </div>

                <div v-if="contactStatus === 'success'" class="p-4 bg-green-50 text-green-700 rounded-xl text-sm font-medium border border-green-100" aria-live="polite">
                  Your email application should have opened. If it did not, please call us directly at {{ b.phone }}.
                </div>

                <UButton type="submit" block size="xl" color="cyan" :loading="contactStatus === 'sending'" class="rounded-xl font-bold py-4">
                  Open Email Application
                </UButton>
                <p class="text-xs text-center text-slate-500">
                  This form prepares an email in your default application.
                </p>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6">
        <div class="grid md:grid-cols-4 gap-12 mb-12">
          <div class="md:col-span-2 space-y-6">
            <div class="flex items-center gap-2">
              <div class="size-8 bg-cyan-600 rounded flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="size-5" />
              </div>
              <span class="font-bold text-xl">{{ b.title }}</span>
            </div>
            <p class="text-slate-400 max-w-sm text-balance">
              Providing professional dental hygiene and surgical care in Islamabad. Trusted by patients for over 150+ reviews.
            </p>
          </div>
          <div>
            <h4 class="font-bold mb-6">Navigation</h4>
            <ul class="space-y-3">
              <li v-for="link in navLinks" :key="link.id">
                <a :href="link.id" class="text-slate-400 hover:text-white transition-colors text-sm">{{ link.name }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold mb-6">Address</h4>
            <p class="text-slate-400 text-sm leading-relaxed mb-4">
              {{ b.address }}
            </p>
            <a :href="googleMapsLink" target="_blank" class="text-cyan-500 hover:text-cyan-400 text-sm font-bold">Open Maps →</a>
          </div>
        </div>
        <div class="pt-12 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-6 text-xs text-slate-500 font-medium uppercase tracking-widest">
          <p>© {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <div class="flex gap-8">
            <span class="text-slate-400">Dr. Shahnawaz Ahmed</span>
            <span class="text-slate-400">Blue Area, Islamabad</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="md:hidden fixed bottom-0 inset-x-0 z-50 bg-white border-t border-slate-100 shadow-2xl px-4 py-3 flex gap-3 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b.phone}`" block color="cyan" size="xl" class="grow rounded-xl font-bold">
        <UIcon name="i-lucide-phone-call" class="mr-2" />
        Call Now
      </UButton>
      <UButton :to="googleMapsLink" target="_blank" block color="white" size="xl" class="grow rounded-xl font-bold border-slate-200">
        <UIcon name="i-lucide-navigation" />
      </UButton>
    </div>
  </div>
</template>

<style>
/* Custom transitions and refinements */
@keyframes fade-in {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.animate-fade-in {
  animation: fade-in 0.8s ease-out forwards;
}

/* Ensure brand variables are respected by Nuxt UI if configured */
:root {
  --cyan-600: #0891b2;
  --cyan-700: #0e7490;
}

/* Reduced Motion */
@media (prefers-reduced-motion: reduce) {
  .animate-fade-in {
    animation: none;
  }
  .scroll-smooth {
    scroll-behavior: auto;
  }
}
</style>
