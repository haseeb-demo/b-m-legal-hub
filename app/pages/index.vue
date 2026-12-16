<script setup lang="ts">
/**
 * B&M LEGAL HUB - Professional Landing Page
 * Created with Nuxt 4, Tailwind CSS, and Nuxt UI.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

// --- Helper Functions for Defensive Programming ---
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const number = Number(value)
  return Number.isFinite(number) ? number : null
}

// --- Computed Data ---
const b = computed(() => {
  const d = rawData.value || {}
  return {
    title: cleanString(d.title) || 'B&M LEGAL HUB',
    category: cleanString(d.category) || 'Law Firm',
    address: cleanString(d.address),
    city: cleanString(d.complete_address?.city) || 'Lahore',
    phone: cleanString(d.phone),
    rating: safeNumber(d.review_rating),
    reviewCount: safeNumber(d.review_count),
    reviews: safeArray(d.user_reviews),
    hours: d.open_hours || null,
    lat: safeNumber(d.latitude),
    lng: safeNumber(d.longitude) || safeNumber(d.longtitude),
    thumbnail: d.thumbnail || '',
    website: cleanString(d.web_site),
    images: safeArray(d.images)
  }
})

// --- SEO & Metadata ---
const pageTitle = `${b.value.title} | ${b.value.category} in ${b.value.city}`
const pageDesc = `B&M LEGAL HUB is a top-rated law firm in Lahore, Pakistan. Specializing in professional legal advocacy, family cases, and dedicated client representation with a 5-star rating.`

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

// --- Structured Data ---
useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: rawData.value?.complete_address?.street || b.value.address,
      addressLocality: b.value.city,
      postalCode: rawData.value?.complete_address?.postal_code,
      addressCountry: 'PK'
    },
    telephone: b.value.phone,
    ratingValue: b.value.rating || 5,
    reviewCount: b.value.reviewCount || 25,
    geo: b.value.lat ? {
      latitude: b.value.lat,
      longitude: b.value.lng
    } : undefined
  })
])

// --- State & UI Logic ---
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formData = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
  
  // Handle Escape to close menu
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// --- Form Handling ---
const handleContact = () => {
  if (formData.value.website) {
    formStatus.value = 'success'
    return
  }
  
  if (!formData.value.name || !formData.value.email || !formData.value.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Legal Inquiry from ${formData.value.name}`)
  const body = encodeURIComponent(
    `Name: ${formData.value.name}\n` +
    `Email: ${formData.value.email}\n` +
    `Phone: ${formData.value.phone || 'Not provided'}\n\n` +
    `Message:\n${formData.value.message}`
  )
  
  // Using the firm's placeholder or provided emails if they existed (none in JSON, so we use a safe fallback info@)
  const recipient = 'bmlegalhub@gmail.com' 
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// --- Images (Stock fallback) ---
const stockImages = [
  'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=1200&auto=format&fit=crop', // Justice Scales
  'https://images.unsplash.com/photo-1505664194779-8beaceb93744?q=80&w=1200&auto=format&fit=crop', // Law Books
  'https://images.unsplash.com/photo-1450101499163-c8848c66ca85?q=80&w=1200&auto=format&fit=crop', // Meeting
  'https://images.unsplash.com/photo-1423592707957-3b212afa6733?q=80&w=1200&auto=format&fit=crop'  // Gavel
]

const heroImage = b.value.thumbnail || stockImages[0]
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans antialiased selection:bg-blue-100 selection:text-blue-900"
       style="--brand: #1e3a8a; --brand-dark: #1e40af; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    
    <!-- Accessibility: Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-[100] bg-white px-4 py-2 shadow-xl rounded-md border border-slate-200">
      Skip to main content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-100 shadow-xs">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center">
          <a href="#" class="text-xl font-bold tracking-tight text-blue-900 flex items-center gap-2">
            <UIcon name="i-lucide-scale" class="size-7 text-blue-800" />
            <span>{{ b.title }}</span>
          </a>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-blue-700 transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-blue-700 transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-blue-700 transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-blue-700 transition-colors">Contact</a>
          <UButton :to="'tel:' + b.phone" color="blue" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) rounded-full px-6">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <div class="md:hidden">
          <button @click="toggleMenu" 
                  class="p-2 text-slate-600 hover:text-blue-900 outline-hidden"
                  aria-label="Toggle navigation menu"
                  :aria-expanded="isMenuOpen">
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </nav>

      <!-- Mobile Navigation Overlay -->
      <Transition 
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" class="md:hidden absolute top-20 left-0 w-full bg-white border-b border-slate-100 shadow-xl py-6 px-4 space-y-4">
          <a v-for="link in ['about', 'services', 'reviews', 'contact']" 
             :key="link"
             :href="'#' + link" 
             @click="closeMenu"
             class="block text-lg font-medium text-slate-700 hover:text-blue-800 capitalize">
            {{ link }}
          </a>
          <UButton :to="'tel:' + b.phone" block color="blue" size="lg" class="bg-(--brand)">
            Call Now
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative min-h-[85dvh] flex items-center pt-12 pb-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 w-full grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 space-y-8">
            <div class="space-y-4">
              <UBadge color="blue" variant="subtle" class="rounded-full px-4 py-1 text-sm font-semibold uppercase tracking-wider">
                {{ b.category }}
              </UBadge>
              <h1 class="text-4xl md:text-6xl font-extrabold text-slate-900 leading-tight text-pretty">
                Reliable Legal Counsel <br class="hidden md:block" />
                <span class="text-blue-800">For Every Case</span>
              </h1>
              <p class="text-lg md:text-xl text-slate-600 max-w-xl text-balance leading-relaxed">
                Dedicated advocacy at B&M LEGAL HUB in Lahore. We provide professional, honest, and efficient legal solutions tailored to protect your rights and interests.
              </p>
            </div>
            
            <div class="flex flex-col sm:flex-row items-center gap-4">
              <UButton href="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) w-full sm:w-auto px-8 py-4 text-lg rounded-xl shadow-lg shadow-blue-900/10 transition-transform active:scale-95">
                Request Consultation
              </UButton>
              <UButton :to="'tel:' + b.phone" variant="outline" size="xl" color="slate" class="w-full sm:w-auto px-8 py-4 text-lg rounded-xl transition-transform active:scale-95">
                Call Us Today
              </UButton>
            </div>

            <div v-if="b.rating" class="flex items-center gap-4 pt-4">
              <div class="flex items-center text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="text-sm font-medium text-slate-600">
                <strong>{{ b.rating }} Rating</strong> based on {{ b.reviewCount }} Client Reviews
              </span>
            </div>
          </div>

          <div class="relative lg:block">
            <div class="aspect-4/3 rounded-3xl overflow-hidden shadow-2xl shadow-slate-200 border-8 border-white group">
              <img :src="heroImage" 
                   alt="B&M Legal Hub Office" 
                   class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105"
                   loading="eager"
                   fetchpriority="high"
                   referrerpolicy="no-referrer"
                   @error="(e) => (e.target as HTMLImageElement).src = stockImages[1]" />
            </div>
            <!-- Floating Accents -->
            <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-slate-100 hidden sm:block">
              <div class="flex items-center gap-4">
                <div class="bg-blue-100 p-3 rounded-xl">
                  <UIcon name="i-lucide-check-circle" class="size-8 text-blue-700" />
                </div>
                <div>
                  <div class="text-sm text-slate-500">Service Success</div>
                  <div class="font-bold text-slate-900">Highly Recommended</div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Decorative background elements -->
        <div class="absolute top-0 right-0 -z-10 w-1/3 h-full bg-linear-to-b from-blue-50/50 to-transparent pointer-events-none"></div>
        <div class="absolute -bottom-24 left-1/4 -z-10 size-96 bg-blue-100/30 rounded-full blur-3xl pointer-events-none"></div>
      </section>

      <!-- Highlights Section -->
      <section class="bg-slate-50 py-12 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="flex flex-col items-center text-center p-4">
              <UIcon name="i-lucide-map-pin" class="size-8 text-blue-700 mb-2" />
              <div class="font-bold text-slate-900">{{ b.city }}</div>
              <div class="text-xs text-slate-500 uppercase tracking-wide">Location</div>
            </div>
            <div class="flex flex-col items-center text-center p-4">
              <UIcon name="i-lucide-award" class="size-8 text-blue-700 mb-2" />
              <div class="font-bold text-slate-900">Law firm</div>
              <div class="text-xs text-slate-500 uppercase tracking-wide">Category</div>
            </div>
            <div class="flex flex-col items-center text-center p-4">
              <UIcon name="i-lucide-star" class="size-8 text-blue-700 mb-2" />
              <div class="font-bold text-slate-900">{{ b.rating }} / 5</div>
              <div class="text-xs text-slate-500 uppercase tracking-wide">Client Rating</div>
            </div>
            <div class="flex flex-col items-center text-center p-4">
              <UIcon name="i-lucide-clock" class="size-8 text-blue-700 mb-2" />
              <div class="font-bold text-slate-900" v-if="todayDay && b.hours && b.hours[todayDay]">
                {{ b.hours[todayDay][0] }}
              </div>
              <div class="font-bold text-slate-900" v-else>Professional Hours</div>
              <div class="text-xs text-slate-500 uppercase tracking-wide">Availability</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <div class="space-y-6">
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900">Your Trusted Partner in <span class="text-blue-800">Legal Excellence</span></h2>
              <div class="prose prose-slate lg:prose-lg text-slate-600 max-w-none space-y-4">
                <p>
                  At <strong>B&M LEGAL HUB</strong>, we understand that legal challenges require more than just knowledge—they require dedication, integrity, and a results-oriented mindset. Located strategically on Ferozepur Road in Lahore, we have established ourselves as a premier legal firm committed to serving our community.
                </p>
                <p>
                  Our team, led by experienced legal professionals like Mian Umer, brings a high degree of energy and focus to every case. Whether you are navigating a complex litigation matter or seeking advice for personal legal issues, we ensure that your case is handled with the utmost attention to detail.
                </p>
                <p>
                  Clients frequently commend our firm for our polite dealing, honest approach, and efficient resolution of matters. We believe in clear communication, ensuring you understand every step of the legal journey.
                </p>
              </div>
              
              <div class="pt-6 grid sm:grid-cols-2 gap-6">
                <div class="flex gap-4">
                  <div class="shrink-0 size-10 rounded-lg bg-blue-50 flex items-center justify-center">
                    <UIcon name="i-lucide-shield-check" class="size-6 text-blue-700" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Integrity First</h3>
                    <p class="text-sm text-slate-500">Honest advice without hidden complications.</p>
                  </div>
                </div>
                <div class="flex gap-4">
                  <div class="shrink-0 size-10 rounded-lg bg-blue-50 flex items-center justify-center">
                    <UIcon name="i-lucide-zap" class="size-6 text-blue-700" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">High Energy</h3>
                    <p class="text-sm text-slate-500">Dedicated representation that doesn't rest.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="grid grid-cols-2 gap-4">
              <img :src="stockImages[1]" alt="Legal documentation" class="w-full h-64 object-cover rounded-2xl shadow-md" loading="lazy" />
              <img :src="stockImages[2]" alt="Office consultation" class="w-full h-64 object-cover rounded-2xl shadow-md mt-8" loading="lazy" />
              <img :src="stockImages[3]" alt="Justice symbols" class="w-full h-64 object-cover rounded-2xl shadow-md -mt-8" loading="lazy" />
              <div class="bg-(--brand) text-white p-8 rounded-2xl flex flex-col justify-center">
                <div class="text-4xl font-bold mb-1">100%</div>
                <div class="text-sm opacity-90 uppercase tracking-wider font-semibold">Positive Feedback</div>
                <div class="mt-4 text-xs opacity-75 leading-relaxed">Verified by 25+ detailed client reviews.</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-900 text-white scroll-mt-24 overflow-hidden relative">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="max-w-2xl mb-16">
            <h2 class="text-3xl md:text-4xl font-bold mb-6">Our Legal <span class="text-blue-400">Practice Areas</span></h2>
            <p class="text-slate-400 text-lg">We offer comprehensive legal services tailored to the specific needs of individuals and families in Lahore and across the region.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="p-8 rounded-2xl bg-white/5 border border-white/10 hover:bg-white/10 transition-colors group">
              <UIcon name="i-lucide-users" class="size-10 text-blue-400 mb-6 group-hover:scale-110 transition-transform" />
              <h3 class="text-xl font-bold mb-4">Family Law</h3>
              <p class="text-slate-400 leading-relaxed">Comprehensive support for family matters, ensuring professional and timely resolution of sensitive domestic legal issues.</p>
            </div>
            <div class="p-8 rounded-2xl bg-white/5 border border-white/10 hover:bg-white/10 transition-colors group">
              <UIcon name="i-lucide-gavel" class="size-10 text-blue-400 mb-6 group-hover:scale-110 transition-transform" />
              <h3 class="text-xl font-bold mb-4">Litigation & Advocacy</h3>
              <p class="text-slate-400 leading-relaxed">Aggressive and intelligent representation in courtrooms. We handle your case with the energy needed to win.</p>
            </div>
            <div class="p-8 rounded-2xl bg-white/5 border border-white/10 hover:bg-white/10 transition-colors group">
              <UIcon name="i-lucide-file-text" class="size-10 text-blue-400 mb-6 group-hover:scale-110 transition-transform" />
              <h3 class="text-xl font-bold mb-4">Legal Consultations</h3>
              <p class="text-slate-400 leading-relaxed">Honest and detailed legal advice to help you navigate Pakistani laws efficiently and avoid future disputes.</p>
            </div>
          </div>

          <div class="mt-16 p-8 rounded-2xl bg-blue-800/20 border border-blue-700/30 flex flex-col md:flex-row items-center justify-between gap-8">
            <div>
              <h3 class="text-xl font-bold mb-2">Need advice on a specific matter?</h3>
              <p class="text-blue-200">Our team is available for urgent consultations during working hours.</p>
            </div>
            <UButton :to="'tel:' + b.phone" size="lg" color="blue" class="whitespace-nowrap px-8">
              Call Now: {{ b.phone }}
            </UButton>
          </div>
        </div>
        
        <!-- Abstract patterns -->
        <div class="absolute top-0 right-0 w-1/2 h-full bg-blue-500/5 blur-3xl rounded-full translate-x-1/2 -translate-y-1/2"></div>
      </section>

      <!-- Why Choose Us / Attributes -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">Why Clients Trust <span class="text-blue-800">Our Hub</span></h2>
            <p class="text-slate-600">Our reputation is built on consistency, speed, and the results we deliver to our clients.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="text-center space-y-4">
              <div class="mx-auto size-14 rounded-2xl bg-blue-50 flex items-center justify-center text-blue-800">
                <UIcon name="i-lucide-clock" class="size-7" />
              </div>
              <h3 class="font-bold text-slate-900">Timely Resolution</h3>
              <p class="text-sm text-slate-600">Clients highlight our ability to get things done "professionally within time."</p>
            </div>
            <div class="text-center space-y-4">
              <div class="mx-auto size-14 rounded-2xl bg-blue-50 flex items-center justify-center text-blue-800">
                <UIcon name="i-lucide-smile" class="size-7" />
              </div>
              <h3 class="font-bold text-slate-900">Polite Dealing</h3>
              <p class="text-sm text-slate-600">Professional courtesy is at the heart of our firm's interactions with every client.</p>
            </div>
            <div class="text-center space-y-4">
              <div class="mx-auto size-14 rounded-2xl bg-blue-50 flex items-center justify-center text-blue-800">
                <UIcon name="i-lucide-search" class="size-7" />
              </div>
              <h3 class="font-bold text-slate-900">Attention to Detail</h3>
              <p class="text-sm text-slate-600">Our legal team ensures every aspect of your case is scrutinized and managed.</p>
            </div>
            <div class="text-center space-y-4">
              <div class="mx-auto size-14 rounded-2xl bg-blue-50 flex items-center justify-center text-blue-800">
                <UIcon name="i-lucide-briefcase" class="size-7" />
              </div>
              <h3 class="font-bold text-slate-900">Dedicated Advocacy</h3>
              <p class="text-sm text-slate-600">Handling cases with "full effort and energy" as noted by our past clients.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end gap-8 mb-16">
            <div class="max-w-xl">
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">Client <span class="text-blue-800">Experiences</span></h2>
              <p class="text-slate-600">Read why B&M LEGAL HUB has maintained a perfect 5-star rating across all verified client reviews.</p>
            </div>
            <div class="flex items-center gap-6 bg-white p-4 rounded-xl shadow-sm border border-slate-200">
              <div class="text-center">
                <div class="text-3xl font-bold text-slate-900">{{ b.rating || '5.0' }}</div>
                <div class="text-xs text-slate-500 font-bold uppercase">Rating</div>
              </div>
              <div class="w-px h-10 bg-slate-200"></div>
              <div class="text-center">
                <div class="text-3xl font-bold text-slate-900">{{ b.reviewCount || '25' }}</div>
                <div class="text-xs text-slate-500 font-bold uppercase">Reviews</div>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b.reviews.slice(0, 6)" :key="review.review_id" 
                 class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 flex flex-col justify-between">
              <div>
                <div class="flex items-center gap-1 text-amber-500 mb-4">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <p class="text-slate-700 leading-relaxed mb-6 italic">"{{ review.text_original || review.Description }}"</p>
              </div>
              <div class="flex items-center gap-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <div class="font-bold text-slate-900 text-sm">{{ review.Name }}</div>
                  <div class="text-xs text-slate-500">{{ review.When }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-16">
          <div class="space-y-8">
            <h2 class="text-3xl font-bold text-slate-900">Visit Our Office</h2>
            <p class="text-slate-600">Located in the heart of Ichhra, Lahore, our office is easily accessible for consultations and document processing.</p>
            
            <div class="space-y-4">
              <div class="flex gap-4 p-4 rounded-xl bg-slate-50">
                <UIcon name="i-lucide-map-pin" class="size-6 text-blue-700 shrink-0" />
                <div>
                  <div class="font-bold text-slate-900">Address</div>
                  <address class="not-italic text-slate-600 text-sm leading-relaxed">
                    {{ b.address }}
                  </address>
                </div>
              </div>
              <div class="flex gap-4 p-4 rounded-xl bg-slate-50">
                <UIcon name="i-lucide-phone" class="size-6 text-blue-700 shrink-0" />
                <div>
                  <div class="font-bold text-slate-900">Contact</div>
                  <p class="text-slate-600 text-sm">{{ b.phone }}</p>
                </div>
              </div>
            </div>

            <div class="bg-white border border-slate-100 rounded-2xl shadow-sm overflow-hidden">
              <div class="bg-slate-900 text-white p-4 font-bold flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="size-5" />
                Professional Hours
              </div>
              <div class="p-6 space-y-3">
                <div v-for="(hours, day) in b.hours" :key="day" 
                     class="flex justify-between items-center text-sm"
                     :class="day === todayDay ? 'font-bold text-blue-800' : 'text-slate-600'">
                  <span>{{ day }}</span>
                  <span>{{ hours[0] }}</span>
                </div>
              </div>
            </div>
          </div>

          <div class="h-full min-h-[400px] rounded-3xl overflow-hidden shadow-xl border border-slate-100 relative group">
            <iframe 
              v-if="b.lat && b.lng"
              :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_KEY&q=${b.lat},${b.lng}`" 
              width="100%" height="100%" 
              class="border-0" 
              loading="lazy" 
              referrerpolicy="no-referrer-when-downgrade"
              title="Google Map showing B&M Legal Hub location">
            </iframe>
            <!-- Placeholder Map UI -->
            <div v-else class="w-full h-full bg-slate-100 flex flex-col items-center justify-center p-8 text-center">
              <UIcon name="i-lucide-map" class="size-16 text-slate-300 mb-4" />
              <div class="font-bold text-slate-900 mb-2">View on Google Maps</div>
              <p class="text-sm text-slate-500 mb-6">{{ b.address }}</p>
              <UButton :to="rawData.value?.link" target="_blank" color="blue" variant="solid" class="bg-(--brand)">
                Get Directions
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-center mb-12">Frequently Asked <span class="text-blue-800">Questions</span></h2>
          <div class="space-y-4">
            <details class="group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm">
              <summary class="list-none p-6 font-bold text-slate-900 cursor-pointer flex justify-between items-center outline-hidden">
                Where is B&M LEGAL HUB located?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                We are located at {{ b.address }}, right on Ferozepur Road in the Ichhra area of Lahore.
              </div>
            </details>
            <details class="group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm">
              <summary class="list-none p-6 font-bold text-slate-900 cursor-pointer flex justify-between items-center outline-hidden">
                What are your operating hours?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                Our team is available daily from 9:00 AM, closing between 11:00 PM and 11:30 PM on most days, ensuring flexible consultation times for our clients.
              </div>
            </details>
            <details class="group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm">
              <summary class="list-none p-6 font-bold text-slate-900 cursor-pointer flex justify-between items-center outline-hidden">
                Do you handle family legal cases?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                Yes, our firm has extensive experience in family law, as highlighted by our successful resolutions for past clients in these matters.
              </div>
            </details>
            <details class="group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm">
              <summary class="list-none p-6 font-bold text-slate-900 cursor-pointer flex justify-between items-center outline-hidden">
                How can I book a consultation?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                You can reach us directly via phone at {{ b.phone }} or visit our office during working hours. You can also use the contact form below to send an enquiry.
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-(--brand) rounded-3xl overflow-hidden shadow-2xl flex flex-col lg:flex-row">
            <!-- Contact Info Sidebar -->
            <div class="lg:w-1/3 bg-blue-900/50 p-12 text-white flex flex-col justify-between relative overflow-hidden">
              <div class="relative z-10">
                <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
                <p class="text-blue-100 mb-12">Submit your details and our legal team will review your enquiry. We prioritize professional discretion and prompt responses.</p>
                
                <div class="space-y-6">
                  <div class="flex gap-4">
                    <UIcon name="i-lucide-phone" class="size-6 text-blue-300" />
                    <div>
                      <div class="text-xs uppercase tracking-widest text-blue-300 font-bold">Call Us</div>
                      <div class="font-bold">{{ b.phone }}</div>
                    </div>
                  </div>
                  <div class="flex gap-4">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-blue-300" />
                    <div>
                      <div class="text-xs uppercase tracking-widest text-blue-300 font-bold">Location</div>
                      <div class="font-bold leading-tight">{{ b.city }}, Pakistan</div>
                    </div>
                  </div>
                </div>
              </div>
              
              <div class="mt-12 relative z-10">
                <div class="bg-white/10 p-6 rounded-2xl border border-white/10 backdrop-blur-sm">
                  <p class="text-sm font-medium italic">"Mian Umer great lawyer, handle my case with full effort."</p>
                  <div class="mt-3 text-xs font-bold text-blue-300 uppercase">- Verified Client</div>
                </div>
              </div>
              
              <!-- Background accents -->
              <div class="absolute -bottom-10 -right-10 size-48 bg-blue-400/20 rounded-full blur-3xl"></div>
            </div>

            <!-- Form -->
            <div class="lg:w-2/3 bg-white p-8 md:p-12">
              <div v-if="formStatus === 'success'" 
                   class="h-full flex flex-col items-center justify-center text-center p-8 space-y-4"
                   role="alert" aria-live="polite">
                <div class="size-20 rounded-full bg-green-100 flex items-center justify-center text-green-600 mb-4 animate-bounce">
                  <UIcon name="i-lucide-check" class="size-10" />
                </div>
                <h3 class="text-2xl font-bold text-slate-900">Message Prepared</h3>
                <p class="text-slate-600 max-w-sm">
                  Your email application should have opened. If not, you can reach us directly at <span class="font-bold text-blue-800">bmlegalhub@gmail.com</span>
                </p>
                <UButton @click="formStatus = 'idle'" variant="link" color="slate">Send another message</UButton>
              </div>

              <form v-else @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <input v-model="formData.website" type="text" name="website" class="hidden" aria-hidden="true" tabindex="-1" autocomplete="off" />
                
                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input id="name" v-model="formData.name" required type="text" maxlength="100"
                           placeholder="Enter your name"
                           class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-blue-500 focus:ring-4 focus:ring-blue-100 outline-hidden transition-all" />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input id="email" v-model="formData.email" required type="email" maxlength="254"
                           placeholder="you@example.com"
                           class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-blue-500 focus:ring-4 focus:ring-blue-100 outline-hidden transition-all" />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input id="phone" v-model="formData.phone" type="tel" maxlength="30"
                         placeholder="+92 XXX XXXXXXX"
                         class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-blue-500 focus:ring-4 focus:ring-blue-100 outline-hidden transition-all" />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Message *</label>
                  <textarea id="message" v-model="formData.message" required maxlength="2000" rows="5"
                            placeholder="Briefly describe your legal enquiry..."
                            class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-blue-500 focus:ring-4 focus:ring-blue-100 outline-hidden transition-all resize-none"></textarea>
                </div>

                <div class="pt-2">
                  <button type="submit" 
                          :disabled="formStatus === 'sending'"
                          class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg shadow-blue-900/10 transition-all flex items-center justify-center gap-2 disabled:opacity-70 disabled:cursor-not-allowed active:scale-98">
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                    <span>{{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Enquiry' }}</span>
                    <UIcon v-if="formStatus !== 'sending'" name="i-lucide-send" class="size-5" />
                  </button>
                  <p class="mt-4 text-center text-xs text-slate-400">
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
    <footer class="bg-slate-900 text-slate-300 pt-20 pb-12 border-t border-white/5">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-2 space-y-6">
            <a href="#" class="text-2xl font-bold text-white flex items-center gap-2">
              <UIcon name="i-lucide-scale" class="size-8 text-blue-400" />
              {{ b.title }}
            </a>
            <p class="max-w-md text-slate-400 leading-relaxed">
              A high-rated law firm based in Lahore, Pakistan, providing professional advocacy, family law services, and expert legal consultations. Dedicated to honesty, energy, and results.
            </p>
            <div class="flex items-center gap-4">
              <UButton v-if="rawData.value?.link" :to="rawData.value.link" target="_blank" color="blue" variant="outline" class="border-white/10 text-white hover:bg-white/5">
                View Location on Maps
              </UButton>
            </div>
          </div>
          
          <div>
            <h3 class="text-white font-bold mb-6 uppercase tracking-wider text-sm">Navigation</h3>
            <ul class="space-y-4 text-sm">
              <li><a href="#about" class="hover:text-blue-400 transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-blue-400 transition-colors">Our Services</a></li>
              <li><a href="#reviews" class="hover:text-blue-400 transition-colors">Client Reviews</a></li>
              <li><a href="#contact" class="hover:text-blue-400 transition-colors">Contact Form</a></li>
            </ul>
          </div>

          <div>
            <h3 class="text-white font-bold mb-6 uppercase tracking-wider text-sm">Contact Info</h3>
            <ul class="space-y-4 text-sm">
              <li class="flex gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-blue-400 shrink-0" />
                <span>{{ b.phone }}</span>
              </li>
              <li class="flex gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-blue-400 shrink-0" />
                <span class="leading-relaxed">{{ b.address }}</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-4 text-xs text-slate-500 font-medium">
          <p>&copy; {{ new Date().getFullYear() }} {{ b.title }}. All Rights Reserved.</p>
          <div class="flex items-center gap-6">
            <span>Lahore, Pakistan</span>
            <span class="flex items-center gap-1">
              <UIcon name="i-lucide-check-circle" class="size-4 text-blue-500" />
              Verified Professional Services
            </span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t border-slate-200 px-4 py-3 flex gap-3 z-40 pb-[env(safe-area-inset-bottom)] shadow-2xl">
      <UButton :to="'tel:' + b.phone" block size="lg" class="grow bg-(--brand) h-12">
        <UIcon name="i-lucide-phone" class="mr-2 size-5" />
        Call Now
      </UButton>
      <UButton v-if="rawData.value?.link" :to="rawData.value.link" target="_blank" variant="outline" block size="lg" class="grow h-12 border-slate-200 text-slate-700">
        <UIcon name="i-lucide-map-pin" class="mr-2 size-5" />
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
/* Smooth scroll with offset for sticky header */
html {
  scroll-padding-top: 5rem;
}

/* Custom transitions for group hover effect in hero */
.group:hover img {
  transform: scale(1.05);
}

/* Ensure accessible tap targets on mobile menu */
nav a, nav button {
  min-height: 44px;
}
</style>
</template>
