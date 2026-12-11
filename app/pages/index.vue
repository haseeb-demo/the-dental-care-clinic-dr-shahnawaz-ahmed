<script setup lang="ts">
/**
 * Professional Landing Page for The Dental Care Clinic (Dr. Shahnawaz Ahmed)
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Unified business data source with defensive access
const b = computed(() => live.value || null)

// --- Helper Functions ---
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function formatAddress(addr: any): string {
  if (!addr) return ''
  const parts = [addr.street, addr.borough, addr.city, addr.postal_code, addr.country].filter(Boolean)
  return parts.join(', ')
}

// --- State Management ---
const isMenuOpen = ref(false)
const currentDay = ref<string | null>(null)
const mounted = ref(false)

onMounted(() => {
  mounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  currentDay.value = days[new Date().getDay()]
  
  // Handle escape key for mobile menu
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

// --- Contact Form Logic ---
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleSubmit = () => {
  if (formStatus.value === 'sending') return
  
  // Simple validation
  if (!form.name.trim() || !form.email.trim() || !form.message.trim()) return
  
  formStatus.value = 'sending'

  // Honeypot check
  if (form.website) {
    setTimeout(() => {
      formStatus.value = 'success'
    }, 1000)
    return
  }

  const recipient = b.value?.emails?.[0] || 'dentist@example.com' // Fallback for email app
  const subject = `Enquiry from ${form.name} via Website`
  const body = `Name: ${form.name}\nEmail: ${form.email}\nPhone: ${form.phone || 'Not provided'}\n\nMessage:\n${form.message}`
  
  const mailtoUrl = `mailto:${recipient}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`
  
  // Open email application
  window.location.href = mailtoUrl
  
  formStatus.value = 'success'
}

// --- SEO & Meta ---
const pageTitle = computed(() => {
  const name = b.value?.title || 'The Dental Care Clinic'
  const city = b.value?.complete_address?.city || 'Islamabad'
  return `${name} | Specialized Dental Clinic in ${city}`
})

const pageDesc = computed(() => {
  return `Expert dental care by Dr. Shahnawaz Ahmed in Islamabad. Rated ${b.value?.review_rating || '4.9'}/5. Services include Cosmetic Dentistry, Implants, Orthodontics, and Pediatric care.`
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Image declarations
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

// --- Structured Data ---
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'Dentist',
    name: b.value?.title,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    ratingValue: b.value?.review_rating,
    reviewCount: b.value?.review_count,
    openingHours: [
      'Mo-Sa 16:00-20:30'
    ]
  })
])

// --- Computed Content ---
const services = computed(() => safeArray(b.value?.categories).filter(s => s !== 'Dental clinic'))
const reviews = computed(() => {
  const all = [...safeArray(b.value?.user_reviews), ...safeArray(b.value?.user_reviews_extended)]
  const unique = Array.from(new Map(all.map(r => [r.review_id || r.Name, r])).values())
  return unique.filter(r => (r.Description || r.text_original)).slice(0, 6)
})

const galleryImages = computed(() => {
  const imgs = safeArray(b.value?.images).map(i => ({ url: i, type: 'business' }))
  if (b.value?.thumbnail) imgs.unshift({ url: b.value.thumbnail, type: 'business' })
  
  // Add customer photos if needed
  reviews.value.forEach(rev => {
    safeArray(rev.Images).forEach(img => {
      if (imgs.length < 9) imgs.push({ url: img, type: 'customer' })
    })
  })
  
  return imgs.slice(0, 9)
})

const faq = [
  {
    q: 'Where is the clinic located?',
    a: `We are located at ${b.value?.complete_address?.street || 'Huma Plaza, Blue Area'}, ${b.value?.complete_address?.city || 'Islamabad'}.`
  },
  {
    q: 'What are your working hours?',
    a: 'The clinic is open Monday to Saturday from 4:00 PM to 8:30 PM. We are closed on Sundays.'
  },
  {
    q: 'How can I book an appointment?',
    a: `You can call us directly at ${b.value?.phone || '+92 335 2114347'} or send an enquiry through our contact form.`
  },
  {
    q: 'What specialized services do you provide?',
    a: 'Our specialties include Cosmetic Dentistry, Dental Implants, Orthodontics (Braces), Pediatric Dentistry, and Emergency Dental Services.'
  }
]
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 selection:bg-sky-100 selection:text-sky-900"
    style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0c4a6e;">
    
    <!-- Accessibility: Skip to Content -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-[100] focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-md">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-xl flex items-center justify-center">
            <UIcon name="i-lucide-tooth" class="size-6 text-white" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900 hidden sm:block">
            DentalCare <span class="text-(--brand-ink)">Clinic</span>
          </span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#location" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Location</a>
          <UButton :to="`tel:${b?.phone}`" color="sky" variant="solid" class="rounded-full px-6 font-semibold shadow-md hover:shadow-lg transition-all">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 text-slate-600 focus:outline-hidden"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <span class="sr-only">Toggle menu</span>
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
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-20 left-0 w-full bg-white border-b border-slate-100 shadow-xl py-6 px-4 flex flex-col gap-4">
          <a v-for="link in ['about', 'services', 'reviews', 'location', 'contact']" :key="link" :href="`#${link}`" @click="isMenuOpen = false" class="text-lg font-medium text-slate-700 capitalize px-2 py-1">
            {{ link }}
          </a>
          <UButton :to="`tel:${b?.phone}`" block color="sky" size="xl" class="mt-2 rounded-xl">
            Book Appointment
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 lg:pt-24 lg:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col lg:flex-row items-center gap-12 lg:gap-20">
          <div class="flex-1 text-center lg:text-left">
            <UBadge variant="subtle" color="sky" class="mb-6 px-3 py-1 text-sm font-semibold rounded-full tracking-wide uppercase">
              <UIcon name="i-lucide-map-pin" class="mr-1 size-3.5" />
              Blue Area, Islamabad
            </UBadge>
            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.1]">
              {{ b?.title || 'The Dental Care Clinic' }}
            </h1>
            <p class="mt-6 text-lg sm:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 leading-relaxed text-pretty">
              Dr. Shahnawaz Ahmed provides compassionate, professional dental care using state-of-the-art sterilization and pain-free techniques. Your smile is our top priority.
            </p>
            
            <div class="mt-10 flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
              <UButton :to="`tel:${b?.phone}`" size="xl" color="sky" class="w-full sm:w-auto px-8 py-4 rounded-xl font-bold shadow-xl shadow-sky-200/50 hover:scale-105 transition-transform">
                Book Appointment
              </UButton>
              <UButton href="#location" variant="ghost" color="gray" size="xl" class="w-full sm:w-auto px-8 font-semibold">
                View Location
              </UButton>
            </div>

            <div class="mt-12 flex items-center justify-center lg:justify-start gap-6">
              <div class="flex flex-col">
                <span class="text-2xl font-bold text-slate-900">{{ b?.review_rating || '4.9' }}</span>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <span class="text-xs text-slate-500 mt-1 uppercase tracking-wider">{{ b?.review_count || '168' }} Reviews</span>
              </div>
              <div class="h-10 w-px bg-slate-200"></div>
              <div class="flex flex-col">
                <span class="text-sm font-semibold text-slate-900">Dr. Shahnawaz Ahmed</span>
                <span class="text-xs text-slate-500 mt-1 uppercase tracking-wider">Lead Specialist</span>
              </div>
            </div>
          </div>

          <div class="flex-1 w-full relative">
            <div class="aspect-4/3 rounded-3xl overflow-hidden shadow-2xl bg-slate-100 group">
              <img 
                v-if="b?.thumbnail"
                :src="b.thumbnail" 
                :alt="b.title"
                fetchpriority="high"
                decoding="async"
                referrerpolicy="no-referrer"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700"
              />
              <div v-else class="w-full h-full flex flex-col items-center justify-center bg-linear-to-br from-sky-50 to-white text-sky-200">
                <UIcon name="i-lucide-hospital" class="size-32" />
                <p class="text-sky-400 font-medium mt-4">The Dental Care Clinic</p>
              </div>
            </div>
            <!-- Decorative Elements -->
            <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-2xl shadow-xl border border-slate-50 hidden sm:flex items-center gap-3">
              <div class="size-10 bg-emerald-100 text-emerald-600 rounded-full flex items-center justify-center">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <div>
                <p class="text-sm font-bold text-slate-900">100% Sterile</p>
                <p class="text-xs text-slate-500">Certified Protocols</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 bg-slate-50/50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Comprehensive Oral Health Services</h2>
            <p class="mt-4 text-slate-600 text-lg">We offer a wide range of specialized dental treatments tailored to your unique needs.</p>
          </div>
          
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(service, idx) in services" 
              :key="idx"
              class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-all hover:-translate-y-1 group"
            >
              <div class="size-14 bg-sky-50 text-(--brand) rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon 
                  :name="service.toLowerCase().includes('child') ? 'i-lucide-baby' : 
                         service.toLowerCase().includes('implant') ? 'i-lucide-microscope' :
                         service.toLowerCase().includes('orthodontist') ? 'i-lucide-align-justify' :
                         'i-lucide-sparkles'" 
                  class="size-7" 
                />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service }}</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Expert care in {{ service.toLowerCase() }}, utilizing modern techniques to ensure patient comfort and lasting results.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- About / Why Us Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row items-center gap-16">
            <div class="flex-1 space-y-8">
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 leading-tight">Setting New Standards in Clinical Excellence</h2>
              <div class="space-y-6">
                <div class="flex gap-4">
                  <div class="shrink-0 size-6 mt-1 text-(--brand)">
                    <UIcon name="i-lucide-check-circle-2" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Uncompromising Hygiene</h4>
                    <p class="mt-1 text-slate-600">Reviewers frequently highlight our commitment to cleanliness and the use of properly sterilized instruments for every procedure.</p>
                  </div>
                </div>
                <div class="flex gap-4">
                  <div class="shrink-0 size-6 mt-1 text-(--brand)">
                    <UIcon name="i-lucide-check-circle-2" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Patient-Centered Comfort</h4>
                    <p class="mt-1 text-slate-600">As mentioned by many female patients, we provide a respectful, professional, and patient-friendly environment where comfort is guaranteed.</p>
                  </div>
                </div>
                <div class="flex gap-4">
                  <div class="shrink-0 size-6 mt-1 text-(--brand)">
                    <UIcon name="i-lucide-check-circle-2" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Comprehensive Follow-up</h4>
                    <p class="mt-1 text-slate-600">We don't just treat; we care. Our post-treatment follow-up protocols ensure your recovery is smooth and complication-free.</p>
                  </div>
                </div>
              </div>
              <UButton href="#contact" variant="soft" color="sky" size="lg" class="rounded-xl px-8 font-bold">
                Learn More About Our Team
              </UButton>
            </div>
            
            <div class="flex-1 w-full grid grid-cols-2 gap-4">
              <div class="space-y-4 pt-12">
                <div class="aspect-square rounded-2xl bg-sky-100 overflow-hidden">
                  <div class="h-full w-full flex items-center justify-center text-sky-400">
                    <UIcon name="i-lucide-stethoscope" class="size-20 opacity-30" />
                  </div>
                </div>
                <div class="aspect-video rounded-2xl bg-slate-900 flex flex-col items-center justify-center text-white p-6 text-center">
                  <span class="text-3xl font-bold">4.9/5</span>
                  <p class="text-xs uppercase tracking-widest text-slate-400 mt-2">Rating</p>
                </div>
              </div>
              <div class="space-y-4">
                <div class="aspect-4/5 rounded-2xl bg-sky-600 p-8 text-white flex flex-col justify-end">
                  <UIcon name="i-lucide-quote" class="size-10 mb-4 opacity-40" />
                  <p class="text-sm font-medium italic">"The clinic was very clean, and instruments were properly sterilized..."</p>
                  <p class="text-xs mt-4 font-bold">— Maria Sial (Reviewer)</p>
                </div>
                <div class="aspect-square rounded-2xl bg-slate-100 overflow-hidden">
                   <div class="h-full w-full flex items-center justify-center text-slate-300">
                    <UIcon name="i-lucide-smile" class="size-20 opacity-30" />
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length >= 3" class="py-24 bg-slate-50 scroll-mt-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="mb-12">
            <h2 class="text-3xl font-bold text-slate-900">Inside the Clinic</h2>
            <p class="mt-2 text-slate-600">Take a look at our clinical environment and patient experiences.</p>
          </div>
          
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 md:gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" 
              class="relative rounded-2xl overflow-hidden shadow-sm hover:shadow-lg transition-all aspect-square group"
              :class="idx === 0 ? 'col-span-2 row-span-2 md:col-span-1 md:row-span-1' : ''"
            >
              <img 
                :src="img.url" 
                alt="Clinic Gallery"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
                class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
              />
              <div v-if="img.type === 'customer'" class="absolute top-2 right-2 px-2 py-1 bg-black/50 backdrop-blur-md rounded-md text-[10px] text-white font-bold uppercase tracking-wider">
                Patient Photo
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900">What Our Patients Say</h2>
              <p class="mt-4 text-slate-600 text-lg">Read feedback from our 160+ satisfied patients.</p>
            </div>
            <UButton :to="b?.link" target="_blank" color="gray" variant="ghost" class="font-bold">
              Read all on Google Maps
              <UIcon name="i-lucide-external-link" class="ml-2 size-4" />
            </UButton>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" class="bg-white p-8 rounded-3xl border border-slate-100 shadow-xs flex flex-col">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  size="lg"
                  class="bg-sky-50 text-(--brand-ink) font-bold"
                />
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name }}</p>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3 fill-current" />
                  </div>
                </div>
              </div>
              <p class="text-slate-600 text-sm leading-relaxed flex-grow">
                "{{ review.text_original || review.Description }}"
              </p>
              <div class="mt-6 pt-6 border-t border-slate-50">
                <span class="text-[10px] uppercase font-bold text-slate-400 tracking-widest">{{ review.When || 'Verified Patient' }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50/50 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-bold text-slate-900">Frequently Asked Questions</h2>
          </div>
          <div class="space-y-4">
            <UAccordion :items="faq.map(f => ({ label: f.q, content: f.a }))" color="sky" variant="ghost" size="xl" class="bg-white rounded-2xl shadow-sm border border-slate-100" />
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="location" class="py-24 scroll-mt-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-16">
            <!-- Business Info & Hours -->
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Visit Our Clinic</h2>
              <div class="space-y-8">
                <div class="flex gap-6">
                  <div class="size-12 rounded-xl bg-sky-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Address</h4>
                    <p class="mt-1 text-slate-600 leading-relaxed">{{ formatAddress(b?.complete_address) || b?.address }}</p>
                    <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${b?.latitude},${b?.longitude || b?.longtitude}`" target="_blank" color="sky" variant="link" class="mt-2 p-0 font-bold">
                      Get Directions
                    </UButton>
                  </div>
                </div>

                <div class="flex gap-6">
                  <div class="size-12 rounded-xl bg-sky-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div class="w-full">
                    <h4 class="font-bold text-slate-900 mb-4">Opening Hours</h4>
                    <div class="space-y-2">
                      <div v-for="(hours, day) in b?.open_hours" :key="day" 
                        class="flex justify-between items-center py-2 border-b border-slate-50 last:border-0"
                        :class="{ 'font-bold text-sky-600': mounted && day === currentDay }"
                      >
                        <span class="text-sm">{{ day }}</span>
                        <span class="text-sm font-medium">{{ Array.isArray(hours) ? hours[0] : hours }}</span>
                      </div>
                    </div>
                  </div>
                </div>

                <div class="flex gap-6">
                  <div class="size-12 rounded-xl bg-sky-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Contact Number</h4>
                    <p class="mt-1 text-slate-600 font-mono tracking-tight">{{ b?.phone }}</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map View -->
            <div class="h-full min-h-[400px] rounded-3xl overflow-hidden shadow-xl border border-slate-100 relative bg-slate-50">
              <iframe
                v-if="b?.latitude && (b?.longitude || b?.longtitude)"
                width="100%"
                height="100%"
                frameborder="0"
                style="border:0"
                :src="`https://www.google.com/maps?q=${b.latitude},${b.longitude || b.longtitude}&hl=es;z=14&output=embed`"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
              <div v-else class="h-full flex flex-col items-center justify-center p-8 text-center">
                <UIcon name="i-lucide-map" class="size-16 text-slate-200 mb-4" />
                <p class="text-slate-400 font-medium">Map view unavailable</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Form Section -->
      <section id="contact" class="py-24 bg-slate-50/50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white rounded-3xl shadow-xl overflow-hidden flex flex-col lg:flex-row border border-slate-100">
            <div class="lg:w-2/5 bg-(--brand) p-12 text-white">
              <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
              <p class="text-sky-100 mb-12">Have a question or want to schedule an appointment? Fill out the form and we'll get back to you as soon as possible.</p>
              
              <div class="space-y-8">
                <div class="flex gap-4">
                  <UIcon name="i-lucide-award" class="size-6 text-sky-200" />
                  <p class="text-sm font-medium">Certified Dental Specialists in Islamabad</p>
                </div>
                <div class="flex gap-4">
                  <UIcon name="i-lucide-sparkles" class="size-6 text-sky-200" />
                  <p class="text-sm font-medium">Pain-free treatment philosophy</p>
                </div>
                <div class="flex gap-4">
                  <UIcon name="i-lucide-heart-pulse" class="size-6 text-sky-200" />
                  <p class="text-sm font-medium">Emergency care available</p>
                </div>
              </div>
            </div>

            <div class="flex-1 p-8 sm:p-12">
              <form @submit.prevent="handleSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" name="website" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-sky-500 focus:border-sky-500 outline-hidden transition-all"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input 
                      id="email" 
                      v-model="form.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-sky-500 focus:border-sky-500 outline-hidden transition-all"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    id="phone" 
                    v-model="form.phone" 
                    type="tel" 
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-sky-500 focus:border-sky-500 outline-hidden transition-all"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Your Message *</label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-sky-500 focus:border-sky-500 outline-hidden transition-all resize-none"
                  ></textarea>
                </div>

                <div class="flex flex-col gap-4">
                  <UButton 
                    type="submit" 
                    size="xl" 
                    block 
                    color="sky" 
                    :disabled="formStatus === 'sending'"
                    class="rounded-xl py-4 font-bold"
                  >
                    {{ formStatus === 'sending' ? 'Opening Email App...' : 'Send Message' }}
                  </UButton>
                  
                  <p class="text-xs text-slate-500 text-center px-4">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <Transition
                  enter-active-class="transition duration-300 ease-out"
                  enter-from-class="opacity-0 translate-y-2"
                  enter-to-class="opacity-100 translate-y-0"
                >
                  <div v-if="formStatus === 'success'" class="p-4 bg-emerald-50 text-emerald-700 rounded-xl border border-emerald-100 text-sm flex items-start gap-3" aria-live="polite">
                    <UIcon name="i-lucide-check-circle" class="size-5 mt-0.5" />
                    <div>
                      <p class="font-bold">Message Draft Created!</p>
                      <p class="mt-1">Your email app should have opened. If it did not, contact us directly at <span class="font-bold">{{ b?.emails?.[0] || b?.phone }}</span>.</p>
                    </div>
                  </div>
                </Transition>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 pt-20 pb-12 text-slate-400">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="space-y-6">
            <div class="flex items-center gap-2">
              <div class="size-8 bg-(--brand) rounded-lg flex items-center justify-center">
                <UIcon name="i-lucide-tooth" class="size-5 text-white" />
              </div>
              <span class="text-lg font-bold text-white tracking-tight">DentalCare Islamabad</span>
            </div>
            <p class="text-sm leading-relaxed">
              Premium dental care in the heart of Blue Area, Islamabad. Led by Dr. Shahnawaz Ahmed, we prioritize hygiene and patient comfort.
            </p>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Clinic</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Our Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Hours & Location</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Services</h4>
            <ul class="space-y-4 text-sm">
              <li v-for="s in services.slice(0, 4)" :key="s">{{ s }}</li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Contact</h4>
            <ul class="space-y-4 text-sm">
              <li class="flex gap-3">
                <UIcon name="i-lucide-phone" class="size-4 text-sky-400" />
                <span>{{ b?.phone }}</span>
              </li>
              <li class="flex gap-3">
                <UIcon name="i-lucide-map-pin" class="size-4 text-sky-400" />
                <span>Blue Area, Islamabad, PK</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-xs">&copy; {{ new Date().getFullYear() }} The Dental Care Clinic (Dr. Shahnawaz Ahmed). All rights reserved.</p>
          <div class="flex gap-6">
            <UButton :to="b?.link" target="_blank" variant="ghost" color="gray" size="xs">Google Maps</UButton>
            <UButton to="https://www.google.com/maps/contrib/111849265420631843946" target="_blank" variant="ghost" color="gray" size="xs">Owner Profile</UButton>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-50 bg-white border-t border-slate-100 px-4 py-3 pb-[calc(12px+env(safe-area-inset-bottom))] shadow-[0_-10px_20px_-5px_rgba(0,0,0,0.1)]">
      <div class="grid grid-cols-2 gap-4">
        <UButton :to="`tel:${b?.phone}`" size="xl" color="sky" block class="rounded-xl font-bold py-3">
          <UIcon name="i-lucide-phone" class="mr-2 size-5" />
          Call
        </UButton>
        <UButton 
          :to="`https://www.google.com/maps/dir/?api=1&destination=${b?.latitude},${b?.longitude || b?.longtitude}`" 
          target="_blank" 
          size="xl" 
          color="gray" 
          variant="solid" 
          block 
          class="rounded-xl font-bold py-3 border border-slate-200"
        >
          <UIcon name="i-lucide-map-pin" class="mr-2 size-5" />
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom transitions for high-quality feel */
.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

@media (prefers-reduced-motion: reduce) {
  .transition-all, .transition-transform, .transition-colors {
    transition: none !important;
  }
}
</style>
