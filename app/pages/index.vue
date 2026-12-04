<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const business = {
  title: "Kings Decoration By Asim",
  category: "Event management company",
  categories: ["Event management company"],
  address: "Ghori Town Phase 4-A Phase 4B Ghauri Town, Islamabad, 44000, Pakistan",
  complete_address: {
    borough: "Ghori Town Phase 4-A Phase 4B Ghauri Town",
    street: "",
    city: "Islamabad",
    postal_code: "44000",
    state: "",
    country: "PK"
  },
  latitude: 33.6186984,
  longitude: 73.14065699999999,
  phone: "+92 347 2215102",
  web_site: "",
  review_count: 20,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 20 },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLej1j55ePRRk-uxhmGi0EGpGsFret-52_flV8M068hn0PjKv2nbamHQRo0wvoZ6Fp0lIkqFwKJeobgExeXQ9_75Xb0nbXmW-9GhvKtP_45ic7z7dtRg3uW3wSpW-QGnO-bbQczT9-5a4oVk=w408-h307-k-no",
  timezone: "Asia/Karachi",
  link: "https://www.google.com/maps/place/Kings+Decoration+By+Asim/data=!4m7!3m6!1s0x38dfebefd67c6313:0xd65eb57290cce393!8m2!3d33.6186984!4d73.140657!16s%2Fg%2F11zxv2td0x!19sChIJE2N81u_r3zgRk-PMkHK1XtY?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  open_hours: {
    Monday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Friday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"]
  },
  user_reviews: [
    {
      Name: "Malik Adnan",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJAhmjnAstzZRbtSz0W_fFTaNOLuSLonIgZG0sM8niIK32lpA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Kings Decoration staff is help full, mehndi event decor kysa m ny bola tha wysa hi same to same laga k diya or bhot achi decor Kiya . Highly recommend for wedding and special occasions.",
      Images: ["https://lh3.googleusercontent.com/grass-cs/AABkmLdTxSfghNEu7dkXaKRz6hlOEGpei7KhznZfPl8P47J1fRHu5dpUW2oqXbLrmmkhDPZBb4lHQclOQ4LOgY9IoQRepWM5MjUtlKFuAH-7dFQWHrZbZ1Vx9ieBYPsb1oHxiKscSMtttr3JecBr=k-no"],
      published_at: "2026-10-18T09:22:52.656735Z"
    },
    {
      Name: "Shafaq Raza",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJXcKu9bu1fAfsjlHPv5oDC1rCIHacAjIlMlwtForA2azRR2w=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Awesome decoration bt Asim for our newly opened cafe TRC at Gulberg, Islamabad.\nTeam dedication was really good and work was performed with great care  and professionalism - -highly recommended",
      Images: ["https://lh3.googleusercontent.com/grass-cs/AABkmLdWEnsGDbbAkxUjWc7pfX-JyfzxOWtIKX_StYhmokfipHpnmSnewtLiFM471OOdAclYgFe1uj58_rom18mxm4vnOjilmyuEWOOzTcwRZBK_p6wXa6ry5idVCpF80xIY4Yaqp5v1-gsG1vdf=k-no"],
      published_at: "2026-11-22T13:28:11.075956Z"
    },
    {
      Name: "Saba Fawad",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIy3pHNoLzlmoOsa4uNQtcFPe8KmWIAjNI2vT17mWeu5MKzNQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Kings Decor arranged my Mehndi function at my home and it was absolutely stunning. It exceeded all my expectations. Their work is highly professional, creative and beautifully done. Highly recommended!",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfq-vLKLRcOBepco2Ft_Y4a69q6mNTZBuS6KdEj_CnPynbi8kXIuJAG9KIwo3osxbJcqzH_zwMrfM4m7ZpKzJ1gFAoeG6gmdUvh1-S-YL2JLRONn0AiMjUVvXn8A8Nf4E3k5Mw3EV4nBbvs=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfczO9HmvlOqYdErNY6zz17Hui5XiNqMcSesNOtS9nfjjBOMu_b75jdiAlzu5FBiqxaUNCM9EfbTFjjNm0r7NZqCUp1aHOthWouSQFCGwCXVCrfm8nRqNKdYpVBKW-7-OkaIZxAAwZZ1UPP=k-no"
      ],
      published_at: "2026-10-12T12:29:50.057114Z"
    },
    {
      Name: "Rafay Rajput",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXzI3WHV4J_H8pASIRfUdVJlZSLEzjT0o1uUGfyldL7iyt9kQvP=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "V good service and reasonable price highly recommended",
      Images: ["https://lh3.googleusercontent.com/grass-cs/AABkmLdoM1vr14fG0hQwtsURSXbL8ccKhs-FDXTHZZnCjYENFIQJJvJzNoSvTCuQv0u0EbgywLFjJ9v9TitVRqtKwMZtyCgluJB87AyEbCyoEco7BEXYC8x5ehuwYSdNucvy88KCMyHCflxLPMfB=k-no"],
      published_at: "2026-09-27T15:51:44.503893Z"
    },
    {
      Name: "Sharjeel Bhatti",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIDukGf3BVgXyGVnBzuI1m72BlalxN0m3r4F8bORR_L4hxn=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Excellent decoration service. The stage setup was beautiful elegentthe perfectly arranged the team was professional friendly and paid attention to every detail highly recommended for weeding birthday and engagement and all kind of event great work and amazing service",
      Images: null,
      published_at: "2026-10-04T19:19:46.955762Z"
    }
  ]
}

const brandStyles = {
  '--brand': '#be185d',
  '--brand-dark': '#9f1239',
  '--brand-soft': '#fdf2f8',
  '--brand-ink': '#831843'
}

const mobileMenuOpen = ref(false)
const todayDayName = ref<string | null>(null)
const expandedReviews = ref<Record<number, boolean>>({})

onMounted(() => {
  try {
    todayDayName.value = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone }).format(new Date())
  } catch {
    todayDayName.value = null
  }
})

const cleanAddress = computed(() => {
  const p = business.complete_address
  const parts = [p.borough, p.city, p.postal_code].filter(Boolean)
  if (parts.length > 0) return parts.join(', ')
  return business.address.replace(/\|/g, '').trim()
})

const telHref = computed(() => {
  if (!business.phone) return ''
  return `tel:${business.phone.replace(/[^\+\d]/g, '')}`
})

const directionsUrl = computed(() => {
  if (business.latitude && business.longitude) {
    return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(business.address)}`
})

const embedMapUrl = computed(() => {
  if (business.latitude && business.longitude) {
    return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
  }
  return `https://www.google.com/maps?q=${encodeURIComponent(business.address)}&output=embed`
})

const galleryImages = computed(() => {
  const list: { url: string; alt: string }[] = []
  if (business.thumbnail) {
    list.push({ url: business.thumbnail, alt: `${business.title} – Event decoration preview` })
  }
  business.user_reviews.forEach((r) => {
    if (r.Images) {
      r.Images.forEach((img) => {
        list.push({ url: img, alt: `Photo shared by ${r.Name} in a Google review` })
      })
    }
  })
  return list
})

const handleImgError = (e: Event) => {
  const target = e.target as HTMLElement
  const container = target.closest('div') || target.parentElement
  if (container) {
    container.style.display = 'none'
  }
}

const toggleReviewExpand = (index: number) => {
  expandedReviews.value[index] = !expandedReviews.value[index]
}

const formatDate = (iso: string) => {
  try {
    const d = new Date(iso)
    return new Intl.DateTimeFormat('en-US', { month: 'short', year: 'numeric' }).format(d)
  } catch {
    return ''
  }
}

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${business.title} | Event management company in Islamabad`,
  description: `Top-rated event management and decoration company in Islamabad, Pakistan. Offering exceptional wedding, mehndi, birthday, and special occasion decoration services with 5-star reviews.`,
  ogTitle: `${business.title} | Event management company in Islamabad`,
  ogDescription: `Top-rated event management and decoration company in Islamabad, Pakistan. Offering exceptional wedding, mehndi, birthday, and special occasion decoration services.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${business.title} | Event management company in Islamabad`,
  twitterDescription: `Top-rated event management and decoration company in Islamabad, Pakistan.`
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
</script>

<template>
  <div :style="brandStyles" class="min-h-screen bg-stone-50 text-stone-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink)">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="text-xl font-serif font-bold tracking-tight text-stone-900 hover:text-(--brand-ink) transition-colors">
          {{ business.title }}
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-stone-900 transition-colors">About</a>
          <a href="#services" class="hover:text-stone-900 transition-colors">Services</a>
          <a v-if="galleryImages.length > 0" href="#gallery" class="hover:text-stone-900 transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-stone-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-stone-900 transition-colors">Hours</a>
          <a href="#contact" class="hover:text-stone-900 transition-colors">Contact</a>
        </nav>

        <!-- Actions -->
        <div class="hidden sm:flex items-center gap-3">
          <a
            v-if="business.phone"
            :href="telHref"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-full text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-xs focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand)"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4" />
            <span>Call Now</span>
          </a>
          <a
            :href="directionsUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-full text-sm font-medium text-stone-700 bg-stone-100 hover:bg-stone-200 transition-colors"
          >
            <UIcon name="i-lucide-map-pin" class="w-4 h-4" />
            <span>Directions</span>
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 focus-visible:outline-2 focus-visible:outline-stone-900"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle mobile menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-stone-200 px-4 pt-2 pb-6 space-y-3">
        <a
          href="#about"
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand-ink)"
          @click="mobileMenuOpen = false"
        >
          About
        </a>
        <a
          href="#services"
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand-ink)"
          @click="mobileMenuOpen = false"
        >
          Services
        </a>
        <a
          v-if="galleryImages.length > 0"
          href="#gallery"
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand-ink)"
          @click="mobileMenuOpen = false"
        >
          Gallery
        </a>
        <a
          href="#reviews"
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand-ink)"
          @click="mobileMenuOpen = false"
        >
          Reviews
        </a>
        <a
          href="#hours"
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand-ink)"
          @click="mobileMenuOpen = false"
        >
          Hours
        </a>
        <a
          href="#contact"
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand-ink)"
          @click="mobileMenuOpen = false"
        >
          Contact
        </a>
        <div class="pt-4 flex flex-col gap-2">
          <a
            v-if="business.phone"
            :href="telHref"
            class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl font-semibold text-white bg-(--brand)"
          >
            <UIcon name="i-lucide-phone" class="w-5 h-5" />
            <span>Call Now</span>
          </a>
          <a
            :href="directionsUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl font-medium text-stone-700 bg-stone-100"
          >
            <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
            <span>Get Directions</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative bg-stone-900 text-white overflow-hidden py-24 lg:py-32">
        <div class="absolute inset-0 z-0 opacity-40">
          <img
            v-if="business.thumbnail"
            :src="business.thumbnail"
            alt="Kings Decoration By Asim – Event management company"
            class="w-full h-full object-cover"
            width="1200"
            height="800"
            loading="eager"
            fetchpriority="high"
            @error="handleImgError"
          />
        </div>
        <div class="absolute inset-0 bg-gradient-to-t from-stone-950 via-stone-900/60 to-stone-950/40 z-10"></div>

        <div class="relative z-20 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full text-xs font-semibold bg-white/10 text-white backdrop-blur-md mb-6 border border-white/15">
              <UIcon name="i-lucide-star" class="w-3.5 h-3.5 text-amber-400 fill-amber-400" />
              <span>{{ business.review_rating }}.0 Rating ({{ business.review_count }} Verified Google Reviews)</span>
            </div>
            
            <h1 class="text-4xl sm:text-6xl lg:text-7xl font-serif font-bold tracking-tight text-white mb-6 text-balance">
              {{ business.title }}
            </h1>

            <p class="text-lg sm:text-xl text-stone-300 mb-8 font-light max-w-2xl text-pretty leading-relaxed">
              Exceptional event management and bespoke stage and venue decoration for weddings, mehndi functions, birthdays, and special occasions in Islamabad.
            </p>

            <div class="flex flex-wrap items-center gap-4">
              <a
                v-if="business.phone"
                :href="telHref"
                class="inline-flex items-center gap-2 px-7 py-4 rounded-full font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-lg hover:shadow-xl text-base"
              >
                <UIcon name="i-lucide-phone" class="w-5 h-5" />
                <span>Call Now</span>
              </a>
              <a
                :href="directionsUrl"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center gap-2 px-7 py-4 rounded-full font-medium text-white bg-white/10 hover:bg-white/20 backdrop-blur-md transition-all border border-white/20 text-base"
              >
                <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                <span>Get Directions</span>
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="bg-white border-b border-stone-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-y md:divide-y-0 md:divide-x divide-stone-100">
            <div class="p-2">
              <p class="text-xs uppercase tracking-wider text-stone-500 font-medium mb-1">Google Rating</p>
              <div class="flex items-center justify-center gap-1.5 text-stone-900 font-serif font-bold text-lg">
                <UIcon name="i-lucide-star" class="w-5 h-5 text-amber-500 fill-amber-500" />
                <span>{{ business.review_rating }}.0 / 5.0</span>
              </div>
            </div>
            <div class="p-2">
              <p class="text-xs uppercase tracking-wider text-stone-500 font-medium mb-1">Total Reviews</p>
              <p class="text-stone-900 font-serif font-bold text-lg">{{ business.review_count }} Reviews</p>
            </div>
            <div class="p-2">
              <p class="text-xs uppercase tracking-wider text-stone-500 font-medium mb-1">Location</p>
              <p class="text-stone-900 font-serif font-bold text-lg truncate px-2">Islamabad</p>
            </div>
            <div class="p-2">
              <p class="text-xs uppercase tracking-wider text-stone-500 font-medium mb-1">Availability</p>
              <p class="text-stone-900 font-serif font-bold text-lg">24/7 Service</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 lg:py-28 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">About the company</span>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
                Crafting memorable moments across Islamabad
              </h2>
              <p class="text-stone-600 text-base sm:text-lg leading-relaxed">
                Kings Decoration By Asim is a premier event management company based in Ghori Town, Islamabad. Known for professional dedication, creativity, and meticulous attention to detail, the team delivers breathtaking stage setups and decor tailored precisely to your vision.
              </p>
              <p class="text-stone-600 text-base leading-relaxed">
                Whether you are planning a vibrant mehndi function at home, a grand wedding celebration, a birthday party, an engagement, or commercial venue decoration like cafe launches, Kings Decoration brings professionalism and care to every project.
              </p>
              <div class="pt-4 flex items-center gap-6">
                <div>
                  <p class="font-serif font-bold text-3xl text-stone-900">100%</p>
                  <p class="text-xs text-stone-500 font-medium mt-0.5">5-Star Satisfaction</p>
                </div>
                <div class="w-px h-10 bg-stone-200"></div>
                <div>
                  <p class="font-serif font-bold text-3xl text-stone-900">20+</p>
                  <p class="text-xs text-stone-500 font-medium mt-0.5">Verified Client Reviews</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="relative rounded-3xl overflow-hidden shadow-2xl bg-stone-200 aspect-4/3">
                <img
                  v-if="business.thumbnail"
                  :src="business.thumbnail"
                  alt="Kings Decoration By Asim setup example"
                  class="w-full h-full object-cover"
                  width="600"
                  height="450"
                  loading="lazy"
                  @error="handleImgError"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services & Offerings -->
      <section id="services" class="py-20 lg:py-28 bg-white border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center mb-16">
            <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Our Specialities</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 mt-2 tracking-tight">
              Event Management & Decoration Services
            </h2>
            <p class="text-stone-600 mt-3 text-base">
              Expertly curated event styling for all your cherished milestones and celebrations.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-8 rounded-3xl bg-stone-50 border border-stone-200/80 hover:border-stone-300 transition-all flex flex-col justify-between">
              <div>
                <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) mb-6">
                  <UIcon name="i-lucide-sparkles" class="w-6 h-6" />
                </div>
                <h3 class="font-serif font-bold text-xl text-stone-900 mb-3">Wedding & Mehndi Decor</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Stunning stage designs, traditional and contemporary mehndi themes, floral arrangements, and personalized event styling crafted to your exact specifications.
                </p>
              </div>
              <div class="mt-8 pt-4 border-t border-stone-200/60 flex items-center justify-between text-xs font-semibold text-stone-500">
                <span>Verified by clients</span>
                <span class="text-(--brand-ink)">Highly Rated</span>
              </div>
            </div>

            <div class="p-8 rounded-3xl bg-stone-50 border border-stone-200/80 hover:border-stone-300 transition-all flex flex-col justify-between">
              <div>
                <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) mb-6">
                  <UIcon name="i-lucide-party-popper" class="w-6 h-6" />
                </div>
                <h3 class="font-serif font-bold text-xl text-stone-900 mb-3">Parties & Engagements</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Professional decoration for birthdays, engagements, anniversaries, and family milestones. Every detail is handled with precision and care.
                </p>
              </div>
              <div class="mt-8 pt-4 border-t border-stone-200/60 flex items-center justify-between text-xs font-semibold text-stone-500">
                <span>Verified by clients</span>
                <span class="text-(--brand-ink)">Highly Rated</span>
              </div>
            </div>

            <div class="p-8 rounded-3xl bg-stone-50 border border-stone-200/80 hover:border-stone-300 transition-all flex flex-col justify-between">
              <div>
                <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) mb-6">
                  <UIcon name="i-lucide-building-2" class="w-6 h-6" />
                </div>
                <h3 class="font-serif font-bold text-xl text-stone-900 mb-3">Commercial Venue Styling</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Professional decoration and styling for newly opened cafes, restaurants, corporate launches, and special commercial events across Islamabad and Rawalpindi.
                </p>
              </div>
              <div class="mt-8 pt-4 border-t border-stone-200/60 flex items-center justify-between text-xs font-semibold text-stone-500">
                <span>Verified by clients</span>
                <span class="text-(--brand-ink)">Highly Rated</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length > 0" id="gallery" class="py-20 lg:py-28 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center mb-16">
            <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Visual Showcase</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 mt-2 tracking-tight">
              Photos shared by guests on Google
            </h2>
            <p class="text-stone-600 mt-3 text-base">
              A glimpse into actual stage setups and event decorations delivered by Kings Decoration By Asim.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(img, idx) in galleryImages.slice(0, 9)"
              :key="idx"
              class="relative rounded-2xl overflow-hidden shadow-md bg-stone-200 aspect-4/3 group"
            >
              <img
                :src="img.url"
                :alt="img.alt"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                width="400"
                height="300"
                loading="lazy"
                @error="handleImgError"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-white border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center mb-16">
            <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Client Trust</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 mt-2 tracking-tight">
              Why clients recommend Kings Decoration
            </h2>
            <p class="text-stone-600 mt-3 text-base">
              Based on genuine reviews and experiences shared by our valued clients.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-8 rounded-3xl bg-stone-50 border border-stone-200">
              <div class="text-amber-500 flex gap-1 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
              </div>
              <p class="text-stone-700 italic text-sm leading-relaxed mb-6">
                "Mehndi event decor kysa m ny bola تھا wysa hi same to same laga k diya or bhot achi decor Kiya."
              </p>
              <p class="text-xs font-semibold text-stone-900">— Malik Adnan</p>
            </div>

            <div class="p-8 rounded-3xl bg-stone-50 border border-stone-200">
              <div class="text-amber-500 flex gap-1 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
              </div>
              <p class="text-stone-700 italic text-sm leading-relaxed mb-6">
                "Team dedication was really good and work was performed with great care and professionalism."
              </p>
              <p class="text-xs font-semibold text-stone-900">— Shafaq Raza</p>
            </div>

            <div class="p-8 rounded-3xl bg-stone-50 border border-stone-200">
              <div class="text-amber-500 flex gap-1 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
              </div>
              <p class="text-stone-700 italic text-sm leading-relaxed mb-6">
                "Exceeded all my expectations. Their work is highly professional, creative and beautifully done."
              </p>
              <p class="text-xs font-semibold text-stone-900">— Saba Fawad</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 lg:py-28 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start mb-16">
            <div class="lg:col-span-5 space-y-4">
              <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Google Reviews</span>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
                Rated 5.0 out of 5 stars
              </h2>
              <p class="text-stone-600 text-base">
                All 20 verified Google reviews are 5-star ratings from satisfied clients across Islamabad.
              </p>
              <div class="pt-2">
                <a
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand-ink) hover:underline"
                >
                  <span>Read all reviews on Google</span>
                  <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 bg-white p-8 rounded-3xl border border-stone-200 shadow-xs space-y-4">
              <div class="flex items-center justify-between pb-4 border-b border-stone-100">
                <div class="flex items-center gap-3">
                  <span class="text-4xl font-serif font-bold text-stone-900">5.0</span>
                  <div>
                    <div class="flex text-amber-500 gap-0.5">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
                    </div>
                    <span class="text-xs text-stone-500 mt-0.5 block">Based on {{ business.review_count }} reviews</span>
                  </div>
                </div>
              </div>

              <div class="space-y-2 pt-2">
                <div v-for="(count, stars) in business.reviews_per_rating" :key="stars" class="flex items-center gap-3 text-sm">
                  <span class="w-8 font-medium text-stone-600">{{ stars }} star</span>
                  <div class="flex-1 h-3 bg-stone-100 rounded-full overflow-hidden">
                    <div
                      class="h-full bg-amber-400 rounded-full"
                      :style="{ width: business.review_count > 0 ? `${(Number(count) / business.review_count) * 100}%` : '0%' }"
                    ></div>
                  </div>
                  <span class="w-8 text-right text-xs text-stone-500">{{ count }}</span>
                </div>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(review, idx) in business.user_reviews"
              :key="idx"
              class="bg-white p-6 rounded-3xl border border-stone-200 shadow-xs flex flex-col justify-between"
            >
              <div>
                <div class="flex items-center justify-between mb-4">
                  <div class="flex items-center gap-3">
                    <img
                      v-if="review.ProfilePicture"
                      :src="review.ProfilePicture"
                      :alt="review.Name"
                      class="w-10 h-10 rounded-full object-cover bg-stone-200"
                      width="40"
                      height="40"
                      loading="lazy"
                      @error="handleImgError"
                    />
                    <div v-else class="w-10 h-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-serif font-bold flex items-center justify-center">
                      {{ review.Name.charAt(0) }}
                    </div>
                    <div>
                      <h3 class="font-semibold text-stone-900 text-sm">{{ review.Name }}</h3>
                      <p class="text-xs text-stone-500">{{ formatDate(review.published_at) }}</p>
                    </div>
                  </div>
                  <div class="flex text-amber-500 gap-0.5">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-3.5 h-3.5 fill-amber-500" />
                  </div>
                </div>

                <p
                  class="text-stone-700 text-sm leading-relaxed whitespace-pre-line"
                  :class="{ 'line-clamp-4': !expandedReviews[idx] }"
                >
                  {{ review.Description }}
                </p>
                <button
                  v-if="review.Description && review.Description.length > 180"
                  type="button"
                  class="text-xs font-semibold text-(--brand-ink) mt-2 hover:underline focus-visible:outline-2 focus-visible:outline-stone-900"
                  @click="toggleReviewExpand(idx)"
                >
                  {{ expandedReviews[idx] ? 'Show less' : 'Read more' }}
                </button>
              </div>

              <div v-if="review.Images && review.Images.length > 0" class="mt-4 pt-4 border-t border-stone-100 flex gap-2 overflow-x-auto">
                <img
                  v-for="(imgUrl, imgIdx) in review.Images"
                  :key="imgIdx"
                  :src="imgUrl"
                  alt="Review attached photo"
                  class="w-16 h-16 rounded-xl object-cover bg-stone-200 shrink-0"
                  width="64"
                  height="64"
                  loading="lazy"
                  @error="handleImgError"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 lg:py-28 bg-white border-y border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Business Hours</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 mt-2 tracking-tight">
              When we are available
            </h2>
            <p class="text-stone-600 mt-3 text-base">
              Open 24 hours a day, every day of the week to serve your event needs.
            </p>
          </div>

          <div class="bg-stone-50 rounded-3xl border border-stone-200 overflow-hidden shadow-xs">
            <div
              v-for="(hoursList, day) in business.open_hours"
              :key="day"
              class="flex items-center justify-between px-6 py-4 border-b border-stone-200/60 last:border-b-0 text-sm"
              :class="{ 'bg-(--brand-soft)/60 font-semibold text-(--brand-ink)': todayDayName === day }"
            >
              <div class="flex items-center gap-2">
                <span class="text-stone-900 font-medium">{{ day }}</span>
                <span v-if="todayDayName === day" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-normal">Today</span>
              </div>
              <div class="text-stone-600 font-medium">
                {{ hoursList.join(', ') }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us -->
      <section id="visit" class="py-20 lg:py-28 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Location</span>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
                Visit our office or book a consultation
              </h2>
              <p class="text-stone-600 text-base leading-relaxed">
                {{ cleanAddress }}
              </p>

              <div class="space-y-4 pt-2">
                <div v-if="business.phone" class="flex items-center gap-4 text-stone-700">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <p class="text-xs text-stone-500 font-medium">Phone Number</p>
                    <a :href="telHref" class="font-semibold text-stone-900 hover:text-(--brand-ink)">{{ business.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4 text-stone-700">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <p class="text-xs text-stone-500 font-medium">Address</p>
                    <p class="font-semibold text-stone-900">{{ cleanAddress }}</p>
                  </div>
                </div>
              </div>

              <div class="pt-4 flex flex-wrap gap-3">
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-6 py-3.5 rounded-full font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-xs"
                >
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4" />
                  <span>Get Directions</span>
                </a>
                <a
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-6 py-3.5 rounded-full font-medium text-stone-700 bg-white hover:bg-stone-100 transition-colors border border-stone-200"
                >
                  <UIcon name="i-lucide-globe" class="w-4 h-4" />
                  <span>View on Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden shadow-xl border border-stone-200 h-96 bg-stone-200">
                <iframe
                  :src="embedMapUrl"
                  class="w-full h-full border-0"
                  allowfullscreen
                  loading="lazy"
                  :title="`Map showing ${business.title}`"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 lg:py-28 bg-white border-t border-stone-200 text-center">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
          <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Get in touch</span>
          <h2 class="text-3xl sm:text-5xl font-serif font-bold text-stone-900 tracking-tight">
            Ready to plan your special occasion?
          </h2>
          <p class="text-stone-600 text-lg max-w-xl mx-auto leading-relaxed">
            Contact Kings Decoration By Asim today for exceptional event management and decoration services in Islamabad.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-4">
            <a
              v-if="business.phone"
              :href="telHref"
              class="inline-flex items-center gap-2 px-8 py-4 rounded-full font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-lg text-base"
            >
              <UIcon name="i-lucide-phone" class="w-5 h-5" />
              <span>Call {{ business.phone }}</span>
            </a>
            <a
              :href="directionsUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 px-8 py-4 rounded-full font-medium text-stone-700 bg-stone-100 hover:bg-stone-200 transition-colors text-base"
            >
              <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
              <span>Get Directions</span>
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
          <div class="space-y-4">
            <h3 class="text-white font-serif font-bold text-lg">{{ business.title }}</h3>
            <p class="text-sm text-stone-400 leading-relaxed">
              Professional event management company providing stunning stage setups and decor for weddings, mehndi functions, birthdays, and special occasions in Islamabad.
            </p>
          </div>

          <div>
            <h4 class="text-white font-semibold text-sm uppercase tracking-wider mb-4">Quick Links</h4>
            <ul class="space-y-2.5 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li v-if="galleryImages.length > 0"><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-semibold text-sm uppercase tracking-wider mb-4">Contact & Location</h4>
            <ul class="space-y-2.5 text-sm">
              <li v-if="business.phone">
                <a :href="telHref" class="hover:text-white transition-colors">{{ business.phone }}</a>
              </li>
              <li>{{ cleanAddress }}</li>
              <li>
                <a :href="business.link" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors underline">
                  View on Google Maps
                </a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-semibold text-sm uppercase tracking-wider mb-4">Hours Summary</h4>
            <p class="text-sm">Monday – Sunday</p>
            <p class="text-sm text-white font-medium mt-1">Open 24 hours</p>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-stone-500">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p>Event management company in Islamabad, Pakistan.</p>
        </div>
      </div>
    </footer>
  </div>
</template>
