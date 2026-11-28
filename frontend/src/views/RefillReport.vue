<template>
  <page-layout title="What to refill">
    <template #chips>
      <v-chip variant="flat" color="primary-tonal" class="font-weight-bold text-tabular">
        {{ glassesStore.freeSkus.toLocaleString('en-US') }} free SKUs
      </v-chip>
      <v-chip variant="tonal" :prepend-icon="mdiFlaskOutline">Experimental</v-chip>
    </template>
    <v-col cols="12" lg="8">
      <page-card title="Glasses to look for" :icon="mdiFormatListChecks" tone="marigold">
        <p class="px-6 py-5 ma-0 text-body-large">
          Pick every row, top first. Each fits past patients who would find nothing in today's
          stock.
        </p>

        <div v-if="error" class="px-6 pb-6">
          <v-alert type="error" variant="tonal" density="comfortable">
            Could not load past campaigns ({{ error }})
          </v-alert>
        </div>
        <v-skeleton-loader v-else-if="!plan" type="list-item@5" />
        <p v-else-if="glassesStore.freeSkus === 0" class="px-6 pb-6 ma-0 text-body-large">
          There are no free SKUs, so there is nothing to refill.
        </p>
        <v-table v-else class="border-t">
          <thead>
            <tr>
              <th class="text-left bg-surface-muted text-medium-emphasis font-weight-bold pl-6">
                Look for, most helpful first
              </th>
              <th class="text-right bg-surface-muted text-medium-emphasis font-weight-bold pr-6">
                Pairs
              </th>
            </tr>
          </thead>
          <tbody class="text-body-large">
            <tr v-for="(rule, idx) in plan.rules" :key="idx">
              <td class="pl-6">
                <div class="d-flex align-center ga-4 py-3">
                  <v-avatar color="marigold-tonal" size="32" class="text-marigold font-weight-bold">
                    {{ idx + 1 }}
                  </v-avatar>
                  {{ describe(rule) }}
                </div>
              </td>
              <td class="text-right pr-6 text-title-large font-weight-bold text-tabular">
                {{ rule.pairs }}
              </td>
            </tr>
            <tr v-if="plan.rest > 0">
              <td class="pl-6">
                <div class="d-flex align-center ga-4 py-3">
                  <v-avatar color="surface-muted" size="32" class="text-medium-emphasis">
                    <v-icon :icon="mdiDotsHorizontal" />
                  </v-avatar>
                  {{
                    plan.rules.length
                      ? 'Any other glasses'
                      : 'Any glasses, stock fits every past patient'
                  }}
                </div>
              </td>
              <td class="text-right pr-6 text-title-large font-weight-bold text-tabular">
                {{ plan.rest }}
              </td>
            </tr>
          </tbody>
        </v-table>
        <template #footer>
          <span class="d-flex align-center ga-2 text-body-medium text-medium-emphasis">
            <v-icon :icon="mdiAutorenew" size="18" />
            Worked out from past campaigns, updates as stock changes
          </span>
          <v-spacer />
          <v-btn
            variant="text"
            color="primary"
            :append-icon="mdiOpenInNew"
            :href="docsUrl"
            target="_blank"
            rel="noopener noreferrer"
          >
            How this works
          </v-btn>
        </template>
      </page-card>
    </v-col>
  </page-layout>
</template>

<script setup lang="ts">
import {
  mdiAutorenew,
  mdiDotsHorizontal,
  mdiFlaskOutline,
  mdiFormatListChecks,
  mdiOpenInNew,
} from '@mdi/js'
import PageLayout from '@/components/PageLayout.vue'
import PageCard from '@/components/PageCard.vue'
import { useGlassesStore } from '@/stores/glasses'
import { useRootStore } from '@/stores/root'
import {
  PastPatient,
  RefillPlan,
  RefillRule,
  cylinderBands,
  planRefill,
  toPatients,
} from '@/lib/refill'
import { Glasses } from '@/model/GlassesModel'
import { displayDiopter } from '@/util/format-glasses'

const docsUrl = '/docs/guide/reports#what-to-refill'

const glassesStore = useGlassesStore()
const rootStore = useRootStore()

const past = shallowRef<{ gone: Glasses[]; patients: PastPatient[] } | null>(null)
const plan = shallowRef<RefillPlan | null>(null)
const error = ref('')
const active = ref(false)

async function load() {
  error.value = ''
  past.value = null
  try {
    const [gone, failed] = await Promise.all([
      glassesStore.getDispensedGlasses(),
      glassesStore.getUnsuccessfulSearches(),
    ])
    past.value = { gone, patients: toPatients(gone, failed) }
  } catch (e) {
    error.value = (e as Error).message
  }
}

// past campaigns load once per visit, the plan follows the stock while the page is open
async function calculate() {
  if (!past.value || !active.value) {
    plan.value = null
    return
  }
  // the calculation takes a moment, let the loading state paint first
  await new Promise((resolve) => setTimeout(resolve))
  const stock = glassesStore.allGlasses
  plan.value = planRefill(
    stock,
    [...stock, ...past.value.gone],
    past.value.patients,
    glassesStore.freeSkus,
  )
}

onActivated(() => {
  active.value = true
  load()
})
onDeactivated(() => (active.value = false))
watch(
  () => rootStore.reimsSite,
  () => active.value && load(),
)
watch([past, () => glassesStore.allGlasses], calculate)

function cylinderText([c0, c1]: [number, number]) {
  const from = displayDiopter(c0 === 0 ? 0 : -(cylinderBands[c0 - 1] + 0.25))
  if (c1 === cylinderBands.length - 1) return c0 === 0 ? 'any cylinder' : `cylinder ${from} or more`
  return `cylinder ${from} to ${displayDiopter(-cylinderBands[c1])}`
}

function describe(rule: RefillRule) {
  const [s0, s1] = rule.sphere.map(displayDiopter)
  return [
    rule.glassesType === 'single' ? 'Single vision' : 'Multifocal',
    s0 === s1 ? `both eyes around ${s0}` : `both eyes ${s0} to ${s1}`,
    cylinderText(rule.cylinder),
  ].join(', ')
}
</script>
