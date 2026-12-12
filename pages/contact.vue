<script setup lang="ts">
import { computed, nextTick, onMounted, reactive, ref, watch } from 'vue'

const config = useRuntimeConfig()
const turnstileSiteKey = config.public.turnstileSiteKey as string
const turnstileToken = ref('')
const turnstileContainer = ref<HTMLElement | null>(null)
const turnstileError = ref('')
let turnstileWidgetId: string | undefined

declare global {
  interface Window {
    turnstile?: {
      render: (element: HTMLElement, options: Record<string, unknown>) => string
      reset: (widgetId?: string) => void
      remove: (widgetId: string) => void
    }
  }
}

const renderTurnstile = async () => {
  await nextTick()
  if (!turnstileSiteKey || !turnstileContainer.value || !window.turnstile) return
  if (turnstileWidgetId) window.turnstile.remove(turnstileWidgetId)
  turnstileToken.value = ''
  turnstileWidgetId = window.turnstile.render(turnstileContainer.value, {
    sitekey: turnstileSiteKey,
    theme: 'light',
    callback: (token: string) => { turnstileToken.value = token; turnstileError.value = '' },
    'expired-callback': () => { turnstileToken.value = ''; turnstileError.value = 'La vérification a expiré. Merci de recommencer.' },
    'error-callback': () => { turnstileToken.value = ''; turnstileError.value = 'La vérification anti-robot est indisponible. Réessayez.' }
  })
}

const loadTurnstile = () => {
  if (window.turnstile) { renderTurnstile(); return }
  const existing = document.querySelector<HTMLScriptElement>('script[data-turnstile-script]')
  if (existing) {
    existing.addEventListener('load', () => renderTurnstile(), { once: true })
    return
  }
  const script = document.createElement('script')
  script.src = 'https://challenges.cloudflare.com/turnstile/v0/api.js?render=explicit'
  script.async = true
  script.defer = true
  script.dataset.turnstileScript = 'true'
  script.onload = () => renderTurnstile()
  script.onerror = () => { turnstileError.value = 'Impossible de charger la vérification anti-robot. Actualisez la page.' }
  document.head.appendChild(script)
}

const menuOpen = ref(false)
const closeMenu = () => { menuOpen.value = false }
const openDropdown = ref('')
const calendarOpen = ref(false)
const calendarMonth = ref(new Date(new Date().getFullYear(), new Date().getMonth(), 1))
const occasions = ['Mariage', 'Naissance', 'Baptême', 'Anniversaire', 'Cérémonie ou tradition', 'Autre événement']
const formulas = ['L’invitation numérique', 'Le site de célébration', 'Un projet particulier ?', 'Je souhaite être conseillée']
const budgets = ['Moins de 100 €', '100 à 250 €', '250 à 500 €', 'Plus de 500 €']
const optionChoices = ['RSVP / confirmation de présence', 'Galerie photos', 'Plan d’accès', 'Programme de l’événement', 'Informations pratiques', 'Hébergement et transports', 'Liste de cadeaux', 'Plan de table', 'Dress code', 'Compte à rebours', 'Livre d’or / messages des invités', 'Autre option']
const monthLabel = computed(() => calendarMonth.value.toLocaleDateString('fr-FR', { month: 'long', year: 'numeric' }))
const calendarDays = computed(() => {
  const year = calendarMonth.value.getFullYear()
  const month = calendarMonth.value.getMonth()
  const firstWeekday = (new Date(year, month, 1).getDay() + 6) % 7
  const daysInMonth = new Date(year, month + 1, 0).getDate()
  return Array.from({ length: 42 }, (_, i) => {
    const day = i - firstWeekday + 1
    if (day < 1 || day > daysInMonth) return { key: `empty-${i}`, day: null, value: '' }
    return { key: `${year}-${month}-${day}`, day, value: `${year}-${String(month + 1).padStart(2, '0')}-${String(day).padStart(2, '0')}` }
  })
})
const changeMonth = (amount: number) => {
  calendarMonth.value = new Date(calendarMonth.value.getFullYear(), calendarMonth.value.getMonth() + amount, 1)
}
const chooseDate = (value: string) => {
  form.date = value
  calendarOpen.value = false
}
const displayDate = computed(() => form.date ? new Date(form.date + 'T12:00:00').toLocaleDateString('fr-FR', { day: 'numeric', month: 'long', year: 'numeric' }) : 'Choisir une date')

const formStartedAt = ref(Date.now())
const sending = ref(false)
const successMessage = ref('')
const submitted = ref(false)
onMounted(() => {
  submitted.value = sessionStorage.getItem('cbyc-contact-submitted') === '1'
})
const errorMessage = ref('')
const currentStep = ref(1)

watch(currentStep, (step) => {
  if (step === 5) loadTurnstile()
  else if (turnstileWidgetId && window.turnstile) window.turnstile.remove(turnstileWidgetId)
  turnstileWidgetId = undefined
  turnstileToken.value = ''
})
const stepError = ref('')
const stepTitles = ['Faisons connaissance', 'Quelle occasion ?', 'Votre projet', 'Les petits détails', 'Votre message']
const stepCount = stepTitles.length
const stepProgress = computed(() => (currentStep.value / stepCount) * 100)

const nextStep = () => {
  stepError.value = ''
  if (currentStep.value === 1 && (!form.prenom.trim() || !form.nom.trim())) {
    stepError.value = 'Indiquez votre prénom et votre nom pour continuer.'
    return
  }
  if (currentStep.value === 1 && (!form.email.trim() || !/^\S+@\S+\.\S+$/.test(form.email))) {
    stepError.value = 'Indiquez une adresse e-mail valide pour continuer.'
    return
  }
  if (currentStep.value === 2 && (!form.occasion || !form.date)) {
    stepError.value = !form.occasion ? 'Choisissez l’occasion que vous souhaitez célébrer.' : 'La date de l’événement est nécessaire pour continuer.'
    return
  }
  if (currentStep.value < stepCount) currentStep.value += 1
}
const startNewRequest = () => {
  sessionStorage.removeItem('cbyc-contact-submitted')
  submitted.value = false
  successMessage.value = ''
  currentStep.value = 1
}
const previousStep = () => {
  stepError.value = ''
  if (currentStep.value > 1) currentStep.value -= 1
}

const form = reactive({
  prenom: '',
  nom: '',
  email: '',
  telephone: '',
  occasion: '',
  date: '',
  formule: '',
  options: [] as string[],
  budget: '',
  message: '',
  consentement: false,
  website: ''
})

const contactRoute = useRoute()
onMounted(() => {
  const selectedModel = typeof contactRoute.query.modele === 'string' ? contactRoute.query.modele : ''
  const selectedOccasion = typeof contactRoute.query.occasion === 'string' ? contactRoute.query.occasion : ''
  if (selectedModel) {
    form.formule = 'L’invitation numérique'
    form.message = `Je souhaite personnaliser le modèle « ${selectedModel} ».`
  }
  if (selectedOccasion) {
    const occasionMap: Record<string, string> = {
      'Mariage': 'Mariage',
      'Naissance & baptême': 'Naissance',
      'Anniversaire': 'Anniversaire',
      'Cérémonie': 'Cérémonie ou tradition'
    }
    form.occasion = occasionMap[selectedOccasion] || ''
  }
})

const toggleOption = (option: string) => {
  const index = form.options.indexOf(option)
  if (index >= 0) form.options.splice(index, 1)
  else form.options.push(option)
}

const submitForm = async () => {
  stepError.value = ''
  if (!form.message.trim()) {
    stepError.value = 'Ajoutez quelques mots sur votre projet pour continuer.'
    return
  }
  if (!turnstileToken.value) {
    stepError.value = 'Merci de valider la vérification anti-robot avant l’envoi.'
    return
  }
  if (!form.consentement) {
    stepError.value = 'Merci de confirmer votre accord pour le traitement des informations.'
    return
  }
  sending.value = true
  successMessage.value = ''
  errorMessage.value = ''

  try {
    await $fetch('/api/contact', {
      method: 'POST',
      body: {
        ...form,
        options: [...form.options],
        website: form.website,
        formStartedAt: formStartedAt.value,
        turnstileToken: turnstileToken.value
      }
    })

    successMessage.value = 'Votre demande a bien été envoyée. Merci pour votre confiance !'
    submitted.value = true
    sessionStorage.setItem('cbyc-contact-submitted', '1')
    Object.assign(form, {
      prenom: '',
      nom: '',
      email: '',
      telephone: '',
      occasion: '',
      date: '',
      formule: '',
      options: [],
      budget: '',
      message: '',
      consentement: false,
      website: ''
    })
    openDropdown.value = ''
    calendarOpen.value = false
    currentStep.value = 1
    stepError.value = ''
  } catch (error: any) {
    errorMessage.value = error?.data?.statusMessage || 'Votre message n’a pas pu être envoyé. Réessayez dans quelques instants.'
  } finally {
    sending.value = false
  }
}
</script>

<template>
  <div class="site-shell contact-page">
    <header class="site-header">
      <a class="brand" href="/" aria-label="C by C, accueil" @click="closeMenu">
        <img class="brand-logo" src="https://raw.githubusercontent.com/chirelhalioua/c-by-c/main/images/logo-c-by-c.png" alt="C by C — Célébrations by Chirel">
      </a>
      <button class="menu-toggle" type="button" :aria-expanded="menuOpen" aria-label="Ouvrir le menu" @click="menuOpen = !menuOpen">
        <span></span><span></span>
      </button>
      <nav class="main-nav contact-page-nav" :class="{ 'is-open': menuOpen }" aria-label="Navigation principale">
        <a href="/" @click="closeMenu">Accueil</a>
        <a href="/occasions" @click="closeMenu">Les occasions</a>
        <a href="/modeles" @click="closeMenu">Nos modèles</a>
        <a href="/formules" @click="closeMenu">Nos formules</a>
        <a class="nav-cta" href="/contact" aria-current="page" @click="closeMenu">Contact <span>↗</span></a>
      </nav>
    </header>

    <main>
      <section class="contact-form-hero section-pad">
        <div class="contact-form-intro">
          <span class="section-eyebrow">PARLONS DE VOTRE PROJET</span>
          <h1>Chaque belle histoire<br>commence par <em>un échange.</em></h1>
          <p>Racontez-moi votre événement, vos envies et les petits détails qui comptent. Même si tout n’est pas encore défini, nous pouvons commencer ici.</p>
          <div class="contact-reassurance"><span>✳</span> Une création pensée avec cœur, pour vous.</div>
        </div>

        <div class="contact-form-layout">
        <form v-if="!submitted" class="project-form" @submit.prevent="submitForm">
          <div class="project-form-heading">
            <span class="section-eyebrow">VOTRE DEMANDE · 2 MINUTES</span>
            <p>Quelques questions simples pour imaginer votre invitation.</p>
          </div>

          <div class="wizard-heading">
            <span class="wizard-step-label">ÉTAPE {{ currentStep }} SUR {{ stepCount }}</span>
            <h3>{{ stepTitles[currentStep - 1] }}</h3>
            <p v-if="currentStep === 1">Commençons par faire connaissance.</p>
            <p v-else-if="currentStep === 2">Quel joli moment préparons-nous ensemble ?</p>
            <p v-else-if="currentStep === 3">Nous ajusterons la création à vos envies.</p>
            <p v-else-if="currentStep === 4">Choisissez seulement ce qui vous serait utile.</p>
            <p v-else>Quelques mots suffisent pour commencer.</p>
          </div>

          <div class="wizard-content" :key="currentStep">
            <div v-if="currentStep === 1" class="wizard-fields">
              <label>Prénom *<input v-model.trim="form.prenom" autocomplete="given-name" placeholder="Votre prénom"></label>
              <label>Nom *<input v-model.trim="form.nom" autocomplete="family-name" placeholder="Votre nom"></label>
              <label class="wizard-field-full">Adresse e-mail *<input v-model.trim="form.email" type="email" autocomplete="email" placeholder="vous@exemple.fr"></label>
              <label class="wizard-field-full">Téléphone <span class="field-optional">(facultatif)</span><input v-model.trim="form.telephone" type="tel" autocomplete="tel" placeholder="06 00 00 00 00"></label>
            </div>

            <div v-else-if="currentStep === 2" class="wizard-fields">
              <div class="wizard-field-full">
                <span class="project-field-label">Quelle occasion souhaitez-vous célébrer ? *</span>
                <div class="wizard-choice-grid">
                  <button v-for="item in occasions" :key="item" type="button" class="wizard-choice" :class="{ 'is-selected': form.occasion === item }" @click="form.occasion = item">{{ item }}<span v-if="form.occasion === item">✓</span></button>
                </div>
              </div>
              <div class="wizard-field-full contact-date-field">
                <span class="project-field-label">Date de l’événement *</span>
                <button type="button" class="contact-date-trigger" :class="{ 'is-selected': form.date }" :aria-expanded="calendarOpen" @click="calendarOpen = !calendarOpen">
                  <span><svg class="contact-date-icon" viewBox="0 0 24 24" aria-hidden="true" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><rect x="3.5" y="5" width="17" height="16" rx="2.5"/><path d="M7.5 3v4M16.5 3v4M3.5 9.5h17"/></svg>{{ displayDate }}</span><span class="contact-date-chevron">{{ calendarOpen ? '−' : '+' }}</span>
                </button>
                <div v-if="calendarOpen" class="contact-calendar" aria-label="Choisir la date de l’événement">
                  <div class="contact-calendar-heading">
                    <button type="button" aria-label="Mois précédent" @click="changeMonth(-1)">‹</button>
                    <strong>{{ monthLabel }}</strong>
                    <button type="button" aria-label="Mois suivant" @click="changeMonth(1)">›</button>
                  </div>
                  <div class="contact-calendar-grid contact-calendar-weekdays">
                    <span v-for="day in ['Lun', 'Mar', 'Mer', 'Jeu', 'Ven', 'Sam', 'Dim']" :key="day">{{ day }}</span>
                  </div>
                  <div class="contact-calendar-grid">
                    <span v-for="day in calendarDays" :key="day.key" class="contact-calendar-cell">
                      <button v-if="day.day" type="button" :class="{ 'is-picked': form.date === day.value }" @click="chooseDate(day.value)">{{ day.day }}</button>
                    </span>
                  </div>
                  <p class="contact-calendar-note">Sélectionnez la date de votre célébration.</p>
                </div>
              </div>
            </div>

            <div v-else-if="currentStep === 3" class="wizard-fields">
              <div class="wizard-field-full">
                <span class="project-field-label">Quelle formule vous attire ?</span>
                <div class="wizard-choice-grid wizard-choice-grid-single">
                  <button v-for="item in formulas" :key="item" type="button" class="wizard-choice" :class="{ 'is-selected': form.formule === item }" @click="form.formule = form.formule === item ? '' : item">{{ item }}<span v-if="form.formule === item">✓</span></button>
                </div>
              </div>
              <div class="wizard-field-full">
                <span class="project-field-label">Quel budget envisagez-vous ?</span>
                <div class="wizard-choice-grid">
                  <button v-for="item in budgets" :key="item" type="button" class="wizard-choice" :class="{ 'is-selected': form.budget === item }" @click="form.budget = form.budget === item ? '' : item">{{ item }}<span v-if="form.budget === item">✓</span></button>
                </div>
              </div>
            </div>

            <div v-else-if="currentStep === 4" class="wizard-fields">
              <div class="wizard-field-full">
                <span class="project-field-label">Des options qui vous intéressent ? <span class="field-optional">(facultatif)</span></span>
                <p class="wizard-help">Choisissez uniquement celles qui vous seraient utiles. Vous pourrez en reparler ensemble.</p>
                <div class="wizard-option-grid">
                  <button v-for="item in optionChoices" :key="item" type="button" class="wizard-option" :class="{ 'is-selected': form.options.includes(item) }" @click="toggleOption(item)"><span class="wizard-option-check">{{ form.options.includes(item) ? '✓' : '+' }}</span>{{ item }}</button>
                </div>
              </div>
            </div>

            <div v-else class="wizard-fields">
              <label class="wizard-field-full">Parlez-moi de votre projet *<textarea v-model.trim="form.message" rows="5" placeholder="L’ambiance souhaitée, le nombre d’invités, vos idées ou les détails importants…"></textarea></label>
              <section class="wizard-field-full turnstile-wrap" aria-label="Vérification de sécurité">
                <div class="turnstile-heading">
                  <span class="turnstile-symbol" aria-hidden="true">✧</span>
                  <div><strong>Un petit contrôle de sécurité</strong><p>Pour protéger votre demande des messages automatisés.</p></div>
                  <span class="turnstile-lock" aria-hidden="true">⌑</span>
                </div>
                <div class="turnstile-widget-surface"><div ref="turnstileContainer"></div></div><p v-if="turnstileError" class="wizard-error" role="alert">{{ turnstileError }}</p></section>
              <div class="contact-honeypot" aria-hidden="true"><label for="contact-website">Ne pas remplir ce champ</label><input id="contact-website" v-model="form.website" type="text" name="website" tabindex="-1" autocomplete="off"></div>
              <label class="project-consent wizard-field-full"><input v-model="form.consentement" type="checkbox"><span>J’accepte que les informations saisies soient utilisées pour répondre à ma demande. *</span></label>
              <p class="project-form-privacy wizard-field-full">Vos informations sont utilisées pour répondre à votre demande. Consultez la page Confidentialité pour en savoir plus sur le traitement de vos données.</p>
            </div>
          </div>

          <p v-if="stepError" class="wizard-error" role="alert">{{ stepError }}</p>
          <div class="wizard-footer">
            <div class="wizard-progress-copy"><span>Votre demande</span><strong>{{ currentStep }} / {{ stepCount }}</strong></div>
            <div class="wizard-progress-track" role="progressbar" :aria-valuenow="currentStep" :aria-valuemin="1" :aria-valuemax="stepCount" :aria-label="'Étape ' + currentStep + ' sur ' + stepCount"><span :style="{ width: stepProgress + '%' }"></span></div>
            <div class="wizard-actions">
              <button v-if="currentStep > 1" class="wizard-back" type="button" @click="previousStep">← Retour</button>
              <span v-else class="wizard-note">Cela ne prend que quelques instants.</span>
              <button v-if="currentStep < stepCount" class="button button-gold wizard-next" type="button" @click="nextStep">Continuer</button>
              <button v-else class="button button-gold project-submit" type="submit" :disabled="sending">
                {{ sending ? 'Envoi en cours…' : 'Envoyer ma demande' }} <span v-if="!sending">↗</span>
              </button>
            </div>
          </div>

          <p v-if="successMessage" class="project-form-privacy" role="status">{{ successMessage }}</p>
          <p v-if="errorMessage" class="project-form-privacy" role="alert">{{ errorMessage }}</p>
        </form>

        <section v-else class="project-form project-success-card" role="status" aria-live="polite">
          <div class="success-icon" aria-hidden="true">✓</div>
          <span class="section-eyebrow">DEMANDE ENVOYÉE</span>
          <h2>Votre message a bien été envoyé</h2>
          <p>Merci pour votre confiance. Votre demande a bien été transmise ; je reviendrai vers vous dès que possible.</p>
          <button class="success-new-request" type="button" @click="startNewRequest">Envoyer une autre demande</button>
          <div class="success-decoration" aria-hidden="true">✳</div>
        </section>
        <aside class="contact-faq" aria-labelledby="contact-faq-title">
          <span class="section-eyebrow">LES RÉPONSES À VOS QUESTIONS</span>
          <h2 id="contact-faq-title">Avant de se lancer</h2>
          <p class="contact-faq-intro">L’essentiel à savoir, en toute simplicité.</p>
          <details class="contact-faq-item">
            <summary>Comment se déroule la création ?</summary>
            <p>Nous échangeons sur votre événement et vos envies, puis je vous propose une solution adaptée. Chaque détail est défini ensemble avant de lancer la création.</p>
          </details>
          <details class="contact-faq-item">
            <summary>Quels sont les tarifs ?</summary>
            <p>Le tarif dépend de la formule et des options choisies. Partagez-moi votre budget dans le formulaire et je pourrai vous orienter vers la solution la plus adaptée.</p>
          </details>
          <details class="contact-faq-item">
            <summary>Quels sont les délais ?</summary>
            <p>Ils varient selon le projet et la date de votre événement. En indiquant votre date dans le formulaire, nous pourrons voir ensemble ce qui est possible.</p>
          </details>
          <details class="contact-faq-item">
            <summary>Puis-je personnaliser mon invitation ?</summary>
            <p>Bien sûr ! Les couleurs, l’ambiance, les textes et les options sont pensés selon vos envies et l’esprit de votre célébration.</p>
          </details>
          <details class="contact-faq-item">
            <summary>Que se passe-t-il après ma demande ?</summary>
            <p>Je prends connaissance de votre projet puis je reviens vers vous pour en discuter et vous proposer une suite adaptée. L’envoi du formulaire est sans engagement.</p>
          </details>
          <details class="contact-faq-item">
            <summary>Que se passe-t-il avant la commande ?</summary>
            <p>Votre formulaire sert uniquement à présenter votre projet et ne vous engage pas. Nous échangeons ensuite sur vos besoins, puis vous recevez une proposition détaillant la prestation, le prix et les délais. Aucune commande n’est confirmée sans votre accord explicite sur ces éléments.</p>
          </details>
          <details class="contact-faq-item">
            <summary>Que se passe-t-il après la commande ?</summary>
            <p>Après votre acceptation du devis et la confirmation des modalités de paiement, la création démarre selon le calendrier convenu. Vous pourrez relire les informations prévues et demander les ajustements inclus dans la proposition. Les modalités de modification, de livraison, d’annulation et de rétractation applicables vous seront communiquées avant la conclusion de la commande.</p>
          </details>
          <details class="contact-faq-item">
            <summary>Et si je change d’avis ?</summary>
            <p>Vous êtes libre de ne pas donner suite à une simple demande de renseignements. Une fois la commande envisagée, les modalités d’annulation et, le cas échéant, le droit de rétractation seront précisés avant votre engagement, conformément aux règles applicables.</p>
          </details>
          <details class="contact-faq-item">
            <summary>Toutes les traditions sont-elles les bienvenues ?</summary>
            <p>Oui. C by C accueille toutes les cultures, religions et traditions, avec une création adaptée à votre histoire.</p>
          </details>
        </aside>
        </div>
      </section>
    </main>

    <footer class="site-footer">
      <div class="footer-main"><a class="footer-brand" href="/"><img src="https://raw.githubusercontent.com/chirelhalioua/c-by-c/main/images/logo-c-by-c.png" alt="C by C — Célébrations by Chirel"></a><p>Les moments qui nous unissent.<br><span>Invitations digitales imaginées avec cœur.</span></p></div>
      <div class="footer-bottom"><span>© {{ new Date().getFullYear() }} C by C — Célébrations by Chirel</span><nav class="footer-legal-links" aria-label="Liens utiles"><a href="/">Accueil</a><a href="/contact">Contact</a><a href="/mentions-legales">Mentions légales</a><a href="/confidentialite">Confidentialité</a><a href="/cgv">CGV</a></nav><span>FAIT AVEC CŒUR PAR <a class="footer-credit-link" href="https://chirelhalioua.fr/" target="_blank" rel="noopener noreferrer">CHIREL</a></span></div>
    </footer>
  </div>
</template>
