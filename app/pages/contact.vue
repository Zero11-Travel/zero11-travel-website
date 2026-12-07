<script setup lang="ts">
import { PhoneIcon, EnvelopeIcon, MapPinIcon, ClockIcon } from '@heroicons/vue/24/outline'

useSeoMeta({
  title: 'Contact Us | Zero11 Travel & Tours',
  ogTitle: 'Contact Us | Zero11 Travel & Tours',
  description: 'Get in touch with Zero11 Travel & Tours for airport transfers, chauffeur drive and tour bookings. Call, WhatsApp or send us an enquiry.',
  ogDescription: 'Get in touch with Zero11 Travel & Tours for airport transfers, chauffeur drive and tour bookings. Call, WhatsApp or send us an enquiry.',
  twitterTitle: 'Contact Us | Zero11 Travel & Tours',
  twitterDescription: 'Call, WhatsApp or send us an enquiry for your next transfer or tour.',
})

const contactDetails = [
  { icon: PhoneIcon, label: 'Phone / WhatsApp', value: '+27 76 873 5815', href: 'tel:+27768735815' },
  { icon: EnvelopeIcon, label: 'Email', value: 'info@zero11travel.co.za', href: 'mailto:info@zero11travel.co.za' },
  { icon: MapPinIcon, label: 'Address', value: '9077 Ivory Park, Sisonke Street, Midrand, 1682', href: undefined },
  { icon: ClockIcon, label: 'Operating Cities', value: 'All the cities in South Africa', href: undefined },
]

const paymentTerms = [
  {
    period: 'Peak holiday periods',
    detail: 'Easter, long weekends, and mid-December to mid-January',
    terms: 'Full payment is required 30 days before arrival.',
  },
  {
    period: 'Rest of the year',
    detail: 'All other travel dates',
    terms: 'A 50% deposit is required 30 days before arrival, with credit card details held as surety for the booking.',
  },
]

const cancellationFees = [
  { window: 'Within 30 days of arrival', fee: '25%' },
  { window: '7 to 2 days before arrival', fee: '50%' },
  { window: 'Less than 2 days before, or a no-show', fee: '100%' },
]
</script>

<template>
  <div>
    <section class="bg-zero11-black py-20">
      <div class="mx-auto max-w-4xl px-6 text-center">
        <p class="mb-3 text-sm font-semibold uppercase tracking-wide text-zero11-orange-500">Get In Touch</p>
        <h1 class="font-heading text-4xl font-bold text-white sm:text-5xl">Book Your Next Trip</h1>
        <p class="mt-5 text-lg text-white/70">
          We give unbeatable rates!
        </p>
        <p class="mt-1 text-lg text-white/70">
          Send us your requirements and we'll come back
          to you with a tailor-made, competitive quote.
        </p>
      </div>
    </section>

    <section class="bg-white py-20">
      <div class="mx-auto grid max-w-6xl gap-12 px-6 lg:grid-cols-5">
        <div class="lg:col-span-3">
          <h2 class="mb-6 font-heading text-2xl font-bold text-zero11-black">Send an Enquiry</h2>
          <ContactForm />
        </div>

        <div class="lg:col-span-2">
          <div class="rounded-2xl border border-black/5 bg-zero11-red-50/40 p-8">
            <h2 class="mb-6 font-heading text-xl font-bold text-zero11-black">Contact Details</h2>
            <ul class="space-y-6">
              <li v-for="detail in contactDetails" :key="detail.label" class="flex items-start gap-3">
                <div class="flex h-10 w-10 shrink-0 items-center justify-center rounded-lg bg-zero11-red-600 text-white">
                  <component :is="detail.icon" class="h-5 w-5" aria-hidden="true" />
                </div>
                <div>
                  <p class="text-xs font-semibold uppercase tracking-wide text-zero11-black/50">{{ detail.label }}</p>
                  <a v-if="detail.href" :href="detail.href" class="text-sm font-medium text-zero11-black hover:text-zero11-red-600">
                    {{ detail.value }}
                  </a>
                  <p v-else class="text-sm font-medium text-zero11-black">{{ detail.value }}</p>
                </div>
              </li>
            </ul>
          </div>

          <div class="mt-6 overflow-hidden rounded-2xl border border-black/5">
            <iframe
              title="Zero11 Travel & Tours location map"
              src="https://www.google.com/maps?q=9077+Ivory+Park,+Sisonke+Street,+Midrand,+1682&output=embed"
              class="h-64 w-full border-0"
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            />
          </div>
        </div>
      </div>
    </section>

    <section class="bg-zero11-red-50/30 py-16">
      <div class="mx-auto max-w-5xl px-6">
        <SectionHeading
          eyebrow="Good to know before you book"
          title="Booking, Payment &amp; Cancellation Policy"
          subtitle="A quick summary of our deposit and cancellation terms, so there are no surprises when you book."
        />
        <div class="mt-12 grid gap-8 lg:grid-cols-2">
          <div class="rounded-2xl border border-black/5 bg-white p-8">
            <h3 class="font-heading text-lg font-bold text-zero11-black">Deposits &amp; payment</h3>
            <ul class="mt-5 space-y-5">
              <li v-for="term in paymentTerms" :key="term.period">
                <p class="font-heading text-sm font-semibold text-zero11-red-600">{{ term.period }}</p>
                <p class="text-xs text-zero11-black/50">{{ term.detail }}</p>
                <p class="mt-1 text-sm leading-relaxed text-zero11-black/70">{{ term.terms }}</p>
              </li>
            </ul>
          </div>

          <div class="rounded-2xl border border-black/5 bg-white p-8">
            <h3 class="font-heading text-lg font-bold text-zero11-black">Cancellation fees</h3>
            <p class="mt-2 text-xs text-zero11-black/50">Charged on the full value of the booking.</p>
            <table class="mt-5 w-full text-left text-sm">
              <thead>
                <tr class="border-b border-black/10 text-xs uppercase tracking-wide text-zero11-black/50">
                  <th scope="col" class="pb-2 font-semibold">If you cancel</th>
                  <th scope="col" class="pb-2 text-right font-semibold">Fee</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-black/5">
                <tr v-for="row in cancellationFees" :key="row.window">
                  <td class="py-3 pr-4 text-zero11-black/70">{{ row.window }}</td>
                  <td class="py-3 text-right font-heading font-bold text-zero11-red-600">{{ row.fee }}</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>
