<template>
  <div class="home-view">
    <div class="info-panel">
      <p v-if="selectedCountries.length === 0">Bir döwlet saýlaň</p>
      <p v-else-if="selectedCountries.length === 1">
        Ilki saýlanan: <strong>{{ getCountryName(selectedCountries[0]) }}</strong>
        <br />
        Indi ikinji döwleti saýlaň
      </p>
      <p v-else>
        <strong>{{ getCountryName(selectedCountries[0]) }}</strong> →
        <strong>{{ getCountryName(selectedCountries[1]) }}</strong>
      </p>
      <button v-if="selectedCountries.length > 0" @click="resetSelection" class="reset-btn">
        Täzeden saýla
      </button>
    </div>

    <div class="map-wrapper">
      <div ref="mapContainer" class="map-container"></div>

      <!-- Burç düwmeleri -->
      <div class="map-controls top-left">
        <button @click="zoomIn" class="control-btn" title="Ulaltmak">+</button>
        <button @click="zoomOut" class="control-btn" title="Kiçeltmek">−</button>
      </div>

      <div class="map-controls top-right">
        <button @click="resetZoom" class="control-btn" title="Täzeden">⟲</button>
      </div>

      <div class="map-controls bottom-left">
        <span class="zoom-level">Zoom: {{ Math.round(zoomLevel * 100) }}%</span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, reactive } from 'vue'
import jsVectorMap from 'jsvectormap'
import 'jsvectormap/dist/jsvectormap.css'
import 'jsvectormap/dist/maps/world.js'

const mapContainer = ref(null)
let mapInstance = null
let mapSvg = null
let animationGroup = null
let flyingCircle = null
let flightPathElement = null

const zoomLevel = ref(1)

const selectedCountries = ref([])
const flyingObject = reactive({
  visible: false,
  x: 0,
  y: 0,
  radius: 8,
  color: '#ff6b6b'
})

const flightPath = reactive({
  d: ''
})

const countryNames = {
  AF: 'Afganistan',
  AL: 'Albaniýa',
  DZ: 'Alžir',
  AD: 'Andorra',
  AO: 'Angola',
  AG: 'Antigua we Barbuda',
  AR: 'Argentina',
  AM: 'Ermenistan',
  AU: 'Awstraliýa',
  AT: 'Awstriýa',
  AZ: 'Azerbaýjan',
  BS: 'Bagama',
  BH: 'Bahreýn',
  BD: 'Bangladeş',
  BB: 'Barbados',
  BY: 'Belarus',
  BE: 'Belgiýa',
  BZ: 'Beliz',
  BJ: 'Benin',
  BT: 'Butan',
  BO: 'Boliwiýa',
  BA: 'Bosniýa we Hersekowina',
  BW: 'Botswana',
  BR: 'Braziliýa',
  BN: 'Bruneý',
  BG: 'Bolgariýa',
  BF: 'Burkina Faso',
  BI: 'Burundi',
  KH: 'Kamboçýa',
  CM: 'Kamerun',
  CA: 'Kanada',
  CV: 'Kabo Verde',
  CF: 'Merkezi Afrika Respublikasy',
  TD: 'Çad',
  CL: 'Çili',
  CN: 'Hytaý',
  CO: 'Kolumbiýa',
  KM: 'Komorlar',
  CG: 'Kongo',
  CR: 'Kosta Rika',
  CI: 'Kot-d\'Iwuar',
  HR: 'Horwatiýa',
  CU: 'Kuba',
  CY: 'Kipr',
  CZ: 'Çehiýa',
  DK: 'Daniýa',
  DJ: 'Jibuti',
  DM: 'Dominika',
  DO: 'Dominik Respublikasy',
  EC: 'Ekwador',
  EG: 'Müsür',
  SV: 'Salwador',
  GQ: 'Ekwatorial Gwineýa',
  ER: 'Eritreýa',
  EE: 'Estoniýa',
  SZ: 'Eswatini',
  ET: 'Etiopiýa',
  FJ: 'Fiji',
  FI: 'Finlýandiýa',
  FR: 'Fransiýa',
  GA: 'Gabon',
  GM: 'Gambiýa',
  GE: 'Gruziýa',
  DE: 'Germaniýa',
  GH: 'Gana',
  GR: 'Gresiýa',
  GD: 'Grenada',
  GT: 'Gwatemala',
  GN: 'Gwineýa',
  GW: 'Gwineýa-Bisau',
  GY: 'Gaýana',
  HT: 'Gaiti',
  HN: 'Gonduras',
  HU: 'Wengriýa',
  IS: 'Islandiýa',
  IN: 'Hindistan',
  ID: 'Indoneziýa',
  IR: 'Eýran',
  IQ: 'Yrak',
  IE: 'Irlandiýa',
  IL: 'Israil',
  IT: 'Italiýa',
  JM: 'Ýamaýka',
  JP: 'Ýaponiýa',
  JO: 'Iordan',
  KZ: 'Gazagystan',
  KE: 'Kenýa',
  KI: 'Kiribati',
  KP: 'Demirgazyk Koreýa',
  KR: 'Günorta Koreýa',
  KW: 'Kuweýt',
  KG: 'Gyrgyzystan',
  LA: 'Laos',
  LV: 'Latwiýa',
  LB: 'Liwan',
  LS: 'Lesoto',
  LR: 'Liberiýa',
  LY: 'Liwiýa',
  LI: 'Lihtenşteýn',
  LT: 'Litwa',
  LU: 'Lýuksemburg',
  MG: 'Madagaskar',
  MW: 'Malawi',
  MY: 'Malaýziýa',
  MV: 'Maldiwler',
  ML: 'Mali',
  MT: 'Malta',
  MH: 'Marşal adalary',
  MR: 'Mawritaniýa',
  MU: 'Mawrikiý',
  MX: 'Meksika',
  FM: 'Mikroneziýa',
  MD: 'Moldowa',
  MC: 'Monako',
  MN: 'Mongoliýa',
  ME: 'Çernogoriýa',
  MA: 'Marokko',
  MZ: 'Mozambik',
  MM: 'Mýanma',
  NA: 'Namibiýa',
  NR: 'Nauru',
  NP: 'Nepal',
  NL: 'Niderlandlar',
  NZ: 'Täze Zelandiýa',
  NI: 'Nikaragua',
  NE: 'Niger',
  NG: 'Nigeriýa',
  MK: 'Demirgazyk Makedoniýa',
  NO: 'Norwegiýa',
  OM: 'Oman',
  PK: 'Pakistan',
  PW: 'Palaw',
  PS: 'Filistin',
  PA: 'Panama',
  PG: 'Papua-Täze Gwineýa',
  PY: 'Paragwaý',
  PE: 'Peru',
  PH: 'Filippinler',
  PL: 'Polşa',
  PT: 'Portugaliýa',
  QA: 'Katar',
  RO: 'Rumyniýa',
  RU: 'Russiýa',
  RW: 'Ruanda',
  KN: 'Sent-Kits we Newis',
  LC: 'Sent-Lýusiýa',
  VC: 'Sent-Winsent we Grenadinler',
  WS: 'Samoa',
  SM: 'San-Marino',
  ST: 'San-Tome we Prinsipi',
  SA: 'Saud Arabystany',
  SN: 'Senegal',
  RS: 'Serbiýa',
  SC: 'Seýşel adalary',
  SL: 'Serra-Leone',
  SG: 'Singapur',
  SK: 'Slowakiýa',
  SI: 'Sloweniýa',
  SB: 'Solomon adalary',
  SO: 'Somali',
  ZA: 'Günorta Afrika',
  SS: 'Günorta Sudan',
  ES: 'Ispaniýa',
  LK: 'Şri-Lanka',
  SD: 'Sudan',
  SR: 'Surinam',
  SE: 'Şwesiýa',
  CH: 'Şweýsariýa',
  SY: 'Siriýa',
  TW: 'Taýwan',
  TJ: 'Täjikistan',
  TZ: 'Tanzaniýa',
  TH: 'Taýland',
  TL: 'Gündogar Timor',
  TG: 'Togo',
  TO: 'Tonga',
  TT: 'Trinidad we Tobago',
  TN: 'Tunis',
  TR: 'Türkiýe',
  TM: 'Türkmenistan',
  TV: 'Tualu',
  UG: 'Uganda',
  UA: 'Ukraina',
  AE: 'BAE',
  GB: 'Beýik Britaniýa',
  US: 'ABŞ',
  UY: 'Urugwaý',
  UZ: 'Özbegistan',
  VU: 'Wanuatu',
  VA: 'Watikan',
  VE: 'Wenesuela',
  VN: 'Wýetnam',
  YE: 'Ýemen',
  ZM: 'Zambiýa',
  ZW: 'Zimbabwe',
  TK: 'Tokelau',
  GF: 'Fransuz Gwineýasy',
  PF: 'Fransuz Polineziýasy',
  NC: 'Täze Kaledoniýa'
}

function getCountryName(code) {
  return countryNames[code] || code
}

function createAnimationElements() {
  if (!mapSvg) return

  animationGroup = document.createElementNS('http://www.w3.org/2000/svg', 'g')
  animationGroup.setAttribute('class', 'animation-layer')

  // Uçuş ýoly
  flightPathElement = document.createElementNS('http://www.w3.org/2000/svg', 'path')
  flightPathElement.setAttribute('stroke', 'rgba(255,100,100,0.5)')
  flightPathElement.setAttribute('stroke-width', '2')
  flightPathElement.setAttribute('fill', 'none')
  flightPathElement.setAttribute('stroke-dasharray', '8,5')
  flightPathElement.setAttribute('opacity', '0')
  animationGroup.appendChild(flightPathElement)

  // 3D Balloon group
  flyingCircle = document.createElementNS('http://www.w3.org/2000/svg', 'g')
  flyingCircle.setAttribute('opacity', '0')

  // SVG defs
  const defs = document.createElementNS('http://www.w3.org/2000/svg', 'defs')

  // Esasy gradient — çuň gyzyl, 3D
  const mainGrad = document.createElementNS('http://www.w3.org/2000/svg', 'radialGradient')
  mainGrad.setAttribute('id', 'bMainGrad')
  mainGrad.setAttribute('cx', '38%')
  mainGrad.setAttribute('cy', '32%')
  mainGrad.setAttribute('r', '65%')
  mainGrad.setAttribute('fx', '38%')
  mainGrad.setAttribute('fy', '32%')
  ;[
    ['0%',   '#ffcccc'],
    ['25%',  '#ff6666'],
    ['60%',  '#ee1111'],
    ['100%', '#990000'],
  ].forEach(([offset, color]) => {
    const s = document.createElementNS('http://www.w3.org/2000/svg', 'stop')
    s.setAttribute('offset', offset)
    s.setAttribute('stop-color', color)
    mainGrad.appendChild(s)
  })
  defs.appendChild(mainGrad)

  // Panel çyzyklary üçin gradient (has goýy)
  const panelGrad = document.createElementNS('http://www.w3.org/2000/svg', 'linearGradient')
  panelGrad.setAttribute('id', 'bPanelGrad')
  panelGrad.setAttribute('x1', '0%'); panelGrad.setAttribute('y1', '0%')
  panelGrad.setAttribute('x2', '100%'); panelGrad.setAttribute('y2', '0%')
  ;[
    ['0%',   'rgba(0,0,0,0.18)'],
    ['50%',  'rgba(0,0,0,0)'],
    ['100%', 'rgba(0,0,0,0.18)'],
  ].forEach(([offset, color]) => {
    const s = document.createElementNS('http://www.w3.org/2000/svg', 'stop')
    s.setAttribute('offset', offset)
    s.setAttribute('stop-color', color)
    panelGrad.appendChild(s)
  })
  defs.appendChild(panelGrad)

  // Ýokary parlak ak şöhle
  const shineGrad = document.createElementNS('http://www.w3.org/2000/svg', 'radialGradient')
  shineGrad.setAttribute('id', 'bShineGrad')
  shineGrad.setAttribute('cx', '40%')
  shineGrad.setAttribute('cy', '28%')
  shineGrad.setAttribute('r', '38%')
  ;[
    ['0%',   'rgba(255,255,255,0.90)'],
    ['60%',  'rgba(255,255,255,0.25)'],
    ['100%', 'rgba(255,255,255,0)'],
  ].forEach(([offset, color]) => {
    const s = document.createElementNS('http://www.w3.org/2000/svg', 'stop')
    s.setAttribute('offset', offset)
    s.setAttribute('stop-color', color)
    shineGrad.appendChild(s)
  })
  defs.appendChild(shineGrad)

  // Basket gradient
  const basketGrad = document.createElementNS('http://www.w3.org/2000/svg', 'linearGradient')
  basketGrad.setAttribute('id', 'bBasketGrad')
  basketGrad.setAttribute('x1', '0%'); basketGrad.setAttribute('y1', '0%')
  basketGrad.setAttribute('x2', '0%'); basketGrad.setAttribute('y2', '100%')
  ;[
    ['0%',   '#c8922a'],
    ['100%', '#7a5010'],
  ].forEach(([offset, color]) => {
    const s = document.createElementNS('http://www.w3.org/2000/svg', 'stop')
    s.setAttribute('offset', offset)
    s.setAttribute('stop-color', color)
    basketGrad.appendChild(s)
  })
  defs.appendChild(basketGrad)

  // Drop shadow filter
  const filter = document.createElementNS('http://www.w3.org/2000/svg', 'filter')
  filter.setAttribute('id', 'bShadow')
  filter.setAttribute('x', '-30%')
  filter.setAttribute('y', '-30%')
  filter.setAttribute('width', '160%')
  filter.setAttribute('height', '160%')
  const feDropShadow = document.createElementNS('http://www.w3.org/2000/svg', 'feDropShadow')
  feDropShadow.setAttribute('dx', '2')
  feDropShadow.setAttribute('dy', '4')
  feDropShadow.setAttribute('stdDeviation', '3')
  feDropShadow.setAttribute('flood-color', 'rgba(0,0,0,0.35)')
  filter.appendChild(feDropShadow)
  defs.appendChild(filter)

  mapSvg.insertBefore(defs, mapSvg.firstChild)

  // ── Balloon body (uly tegelek şar) ──
  // B = 30 radius, merkezi (0, -32)
  const B = 30

  // Esasy şar
  const body = document.createElementNS('http://www.w3.org/2000/svg', 'circle')
  body.setAttribute('cx', '0')
  body.setAttribute('cy', String(-B - 2))
  body.setAttribute('r', String(B))
  body.setAttribute('fill', 'url(#bMainGrad)')
  body.setAttribute('filter', 'url(#bShadow)')

  // Panel çyzyklary (4 sany dik zolak)
  const panels = document.createElementNS('http://www.w3.org/2000/svg', 'ellipse')
  panels.setAttribute('cx', '0')
  panels.setAttribute('cy', String(-B - 2))
  panels.setAttribute('rx', String(B))
  panels.setAttribute('ry', String(B))
  panels.setAttribute('fill', 'url(#bPanelGrad)')

  // Çyzyk 1
  const line1 = document.createElementNS('http://www.w3.org/2000/svg', 'line')
  line1.setAttribute('x1', '0'); line1.setAttribute('y1', String(-B*2 - 2))
  line1.setAttribute('x2', '0'); line1.setAttribute('y2', String(-2))
  line1.setAttribute('stroke', 'rgba(0,0,0,0.12)')
  line1.setAttribute('stroke-width', '1')

  const line2 = document.createElementNS('http://www.w3.org/2000/svg', 'line')
  line2.setAttribute('x1', String(-B*0.7)); line2.setAttribute('y1', String(-B*2 + 8))
  line2.setAttribute('x2', String(-B*0.7)); line2.setAttribute('y2', String(-6))
  line2.setAttribute('stroke', 'rgba(0,0,0,0.10)')
  line2.setAttribute('stroke-width', '0.8')

  const line3 = document.createElementNS('http://www.w3.org/2000/svg', 'line')
  line3.setAttribute('x1', String(B*0.7)); line3.setAttribute('y1', String(-B*2 + 8))
  line3.setAttribute('x2', String(B*0.7)); line3.setAttribute('y2', String(-6))
  line3.setAttribute('stroke', 'rgba(0,0,0,0.10)')
  line3.setAttribute('stroke-width', '0.8')

  // Ýokary parlak şöhle
  const shine = document.createElementNS('http://www.w3.org/2000/svg', 'ellipse')
  shine.setAttribute('cx', String(-B * 0.28))
  shine.setAttribute('cy', String(-B - 2 - B * 0.3))
  shine.setAttribute('rx', String(B * 0.42))
  shine.setAttribute('ry', String(B * 0.30))
  shine.setAttribute('fill', 'url(#bShineGrad)')

  // Aşaky çyzyklar (sebede birikdirýän ýüpler)
  const ropeLeft = document.createElementNS('http://www.w3.org/2000/svg', 'line')
  ropeLeft.setAttribute('x1', String(-B * 0.55)); ropeLeft.setAttribute('y1', '-2')
  ropeLeft.setAttribute('x2', '-10'); ropeLeft.setAttribute('y2', '12')
  ropeLeft.setAttribute('stroke', '#aaa')
  ropeLeft.setAttribute('stroke-width', '1.2')

  const ropeRight = document.createElementNS('http://www.w3.org/2000/svg', 'line')
  ropeRight.setAttribute('x1', String(B * 0.55)); ropeRight.setAttribute('y1', '-2')
  ropeRight.setAttribute('x2', '10'); ropeRight.setAttribute('y2', '12')
  ropeRight.setAttribute('stroke', '#aaa')
  ropeRight.setAttribute('stroke-width', '1.2')

  // Salkym ýüpler
  const ropeML = document.createElementNS('http://www.w3.org/2000/svg', 'line')
  ropeML.setAttribute('x1', '-5'); ropeML.setAttribute('y1', '-2')
  ropeML.setAttribute('x2', '-10'); ropeML.setAttribute('y2', '12')
  ropeML.setAttribute('stroke', '#aaa')
  ropeML.setAttribute('stroke-width', '0.8')

  const ropeMR = document.createElementNS('http://www.w3.org/2000/svg', 'line')
  ropeMR.setAttribute('x1', '5'); ropeMR.setAttribute('y1', '-2')
  ropeMR.setAttribute('x2', '10'); ropeMR.setAttribute('y2', '12')
  ropeMR.setAttribute('stroke', '#aaa')
  ropeMR.setAttribute('stroke-width', '0.8')

  // Sebediň gapdalky çarçuwasy
  const basketWrap = document.createElementNS('http://www.w3.org/2000/svg', 'rect')
  basketWrap.setAttribute('x', '-12')
  basketWrap.setAttribute('y', '12')
  basketWrap.setAttribute('width', '24')
  basketWrap.setAttribute('height', '14')
  basketWrap.setAttribute('rx', '2')
  basketWrap.setAttribute('fill', 'url(#bBasketGrad)')
  basketWrap.setAttribute('stroke', '#5a3a08')
  basketWrap.setAttribute('stroke-width', '1')

  // Sebediň içi
  const basketInner = document.createElementNS('http://www.w3.org/2000/svg', 'rect')
  basketInner.setAttribute('x', '-10')
  basketInner.setAttribute('y', '14')
  basketInner.setAttribute('width', '20')
  basketInner.setAttribute('height', '10')
  basketInner.setAttribute('rx', '1')
  basketInner.setAttribute('fill', 'rgba(0,0,0,0.15)')

  // Sebediň dik çyzyklary
  const bLine1 = document.createElementNS('http://www.w3.org/2000/svg', 'line')
  bLine1.setAttribute('x1', '-4'); bLine1.setAttribute('y1', '12')
  bLine1.setAttribute('x2', '-4'); bLine1.setAttribute('y2', '26')
  bLine1.setAttribute('stroke', '#5a3a08'); bLine1.setAttribute('stroke-width', '1')

  const bLine2 = document.createElementNS('http://www.w3.org/2000/svg', 'line')
  bLine2.setAttribute('x1', '4'); bLine2.setAttribute('y1', '12')
  bLine2.setAttribute('x2', '4'); bLine2.setAttribute('y2', '26')
  bLine2.setAttribute('stroke', '#5a3a08'); bLine2.setAttribute('stroke-width', '1')

  // Sebediň gorizontal çyzgysy
  const bLineH = document.createElementNS('http://www.w3.org/2000/svg', 'line')
  bLineH.setAttribute('x1', '-12'); bLineH.setAttribute('y1', '19')
  bLineH.setAttribute('x2', '12'); bLineH.setAttribute('y2', '19')
  bLineH.setAttribute('stroke', '#5a3a08'); bLineH.setAttribute('stroke-width', '0.8')

  flyingCircle.appendChild(body)
  flyingCircle.appendChild(panels)
  flyingCircle.appendChild(line1)
  flyingCircle.appendChild(line2)
  flyingCircle.appendChild(line3)
  flyingCircle.appendChild(shine)
  flyingCircle.appendChild(ropeLeft)
  flyingCircle.appendChild(ropeRight)
  flyingCircle.appendChild(ropeML)
  flyingCircle.appendChild(ropeMR)
  flyingCircle.appendChild(basketWrap)
  flyingCircle.appendChild(basketInner)
  flyingCircle.appendChild(bLine1)
  flyingCircle.appendChild(bLine2)
  flyingCircle.appendChild(bLineH)

  animationGroup.appendChild(flyingCircle)
  mapSvg.appendChild(animationGroup)
}

function getCountryCenters() {
  if (!mapSvg) return {}

  const paths = mapSvg.querySelectorAll('path')
  const centers = {}

  const svgCTM = mapSvg.getScreenCTM()
  if (!svgCTM) return {}
  const inverseCTM = svgCTM.inverse()

  paths.forEach((path) => {
    const code = path.getAttribute('data-code')
    if (code) {
      const rect = path.getBoundingClientRect()
      const screenCenterX = rect.left + rect.width / 2
      const screenCenterY = rect.top + rect.height / 2

      const svgPoint = mapSvg.createSVGPoint()
      svgPoint.x = screenCenterX
      svgPoint.y = screenCenterY
      const localPoint = svgPoint.matrixTransform(inverseCTM)

      centers[code] = {
        x: localPoint.x,
        y: localPoint.y
      }
    }
  })

  return centers
}

function animateFlight(fromCode, toCode) {
  const centers = getCountryCenters()
  const from = centers[fromCode]
  const to = centers[toCode]

  if (!from || !to || !flightPathElement || !flyingCircle) return

  const startX = from.x
  const startY = from.y
  const endX = to.x
  const endY = to.y

  // Bezier kontrol noktasy — arkaýyn ýokary galmak üçin
  const midX = (startX + endX) / 2
  const dist = Math.sqrt((endX - startX) ** 2 + (endY - startY) ** 2)
  const arcHeight = Math.max(60, dist * 0.35)
  const midY = Math.min(startY, endY) - arcHeight

  const duration = 5500
  const startTime = performance.now()

  flightPathElement.setAttribute('d', `M ${startX} ${startY} Q ${midX} ${midY} ${endX} ${endY}`)
  flightPathElement.setAttribute('opacity', '0.6')

  function animate(currentTime) {
    const elapsed = currentTime - startTime
    const progress = Math.min(elapsed / duration, 1)

    // Ease in-out (tebigy ýuwaş başlap ýuwaş durýar)
    const eased = progress < 0.5
      ? 2 * progress * progress
      : 1 - Math.pow(-2 * progress + 2, 2) / 2

    const t = eased
    const mt = 1 - t

    const x = mt * mt * startX + 2 * mt * t * midX + t * t * endX
    const y = mt * mt * startY + 2 * mt * t * midY + t * t * endY

    // Haýal sallanma (ýel effekti)
    const sway = Math.sin(progress * Math.PI * 4) * 4
    // Ölçeg: 1.0 doly ölçeg (uly), + biraz puls
    const scaleVal = 1.0 + Math.sin(progress * Math.PI) * 0.12

    flyingCircle.setAttribute(
      'transform',
      `translate(${x + sway}, ${y}) scale(${scaleVal})`
    )

    const opacity = progress < 0.06
      ? progress / 0.06
      : progress > 0.90
        ? (1 - progress) / 0.10
        : 1

    flyingCircle.setAttribute('opacity', String(opacity))

    if (progress < 1) {
      requestAnimationFrame(animate)
    } else {
      setTimeout(() => {
        flyingCircle.setAttribute('opacity', '0')
        flightPathElement.setAttribute('opacity', '0')
      }, 400)
    }
  }

  requestAnimationFrame(animate)
}

function resetSelection() {
  selectedCountries.value = []

  if (mapSvg) {
    const paths = mapSvg.querySelectorAll('path')
    paths?.forEach((path) => {
      path.style.fill = ''
    })
  }

  if (flyingCircle) flyingCircle.setAttribute('opacity', '0')
  if (flightPathElement) flightPathElement.setAttribute('opacity', '0')
}

function applyZoom() {
  if (mapSvg) {
    mapSvg.style.transform = `scale(${zoomLevel.value})`
    mapSvg.style.transformOrigin = 'center center'
  }
}

function zoomIn() {
  zoomLevel.value = Math.min(zoomLevel.value + 0.2, 3)
  applyZoom()
}

function zoomOut() {
  zoomLevel.value = Math.max(zoomLevel.value - 0.2, 0.5)
  applyZoom()
}

function resetZoom() {
  zoomLevel.value = 1
  applyZoom()
}

onMounted(() => {
  mapInstance = new jsVectorMap({
    selector: mapContainer.value,
    map: 'world',
    backgroundColor: '#a5bfdd',
    regionStyle: {
      initial: {
        fill: '#e0e0e0',
        stroke: '#808080',
        strokeWidth: 0.5
      },
      hover: {
        fill: '#66bb6a',
        stroke: '#388e3c',
        strokeWidth: 1
      },
      selected: {
        fill: '#4CAF50'
      }
    },
    onRegionClick: (event, code) => {
      if (selectedCountries.value.length >= 2) {
        selectedCountries.value = [code]

        if (flyingCircle) flyingCircle.setAttribute('opacity', '0')
        if (flightPathElement) flightPathElement.setAttribute('opacity', '0')

        const paths = mapSvg?.querySelectorAll('path')
        paths?.forEach((path) => {
          path.style.fill = ''
        })
        event.target.style.fill = '#4CAF50'
      } else {
        if (!selectedCountries.value.includes(code)) {
          selectedCountries.value.push(code)
          event.target.style.fill = '#4CAF50'

          if (selectedCountries.value.length === 2) {
            setTimeout(() => {
              animateFlight(selectedCountries.value[0], selectedCountries.value[1])
            }, 100)
          }
        }
      }
    }
  })

  // SVG-ni al we animasiýa elementlerini goş
  mapSvg = mapContainer.value?.querySelector('svg')
  if (mapSvg) {
    createAnimationElements()
  }
})

onUnmounted(() => {
  if (animationGroup && mapSvg) {
    mapSvg.removeChild(animationGroup)
  }
})
</script>

<style scoped>
.home-view {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: #a5bfdd;
}

.info-panel {
  background: rgba(255, 255, 255, 0.95);
  padding: 12px 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 20px;
  z-index: 100;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.info-panel p {
  margin: 0;
  font-size: 16px;
  color: #333;
}

.info-panel strong {
  color: #ff6b6b;
}

.reset-btn {
  padding: 8px 16px;
  background: #ff6b6b;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: background 0.3s;
}

.reset-btn:hover {
  background: #e55555;
}

.map-wrapper {
  flex: 1;
  position: relative;
  overflow: hidden;
}

.map-container {
  width: 100%;
  height: 100%;
  overflow: hidden;
}

.map-container :deep(svg) {
  width: 100%;
  height: 100%;
  transition: transform 0.3s ease;
}

/* Burç düwmeleri */
.map-controls {
  position: absolute;
  display: flex;
  gap: 5px;
  z-index: 50;
}

.top-left {
  top: 10px;
  left: 10px;
}

.top-right {
  top: 10px;
  right: 10px;
}

.bottom-left {
  bottom: 10px;
  left: 10px;
}

.control-btn {
  width: 36px;
  height: 36px;
  border: none;
  border-radius: 6px;
  background: rgba(255, 255, 255, 0.95);
  color: #333;
  font-size: 20px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 2px 8px rgba(0,0,0,0.15);
  transition: all 0.2s;
}

.control-btn:hover {
  background: #fff;
  transform: scale(1.05);
}

.control-btn:active {
  transform: scale(0.95);
}

.zoom-level {
  background: rgba(255, 255, 255, 0.95);
  padding: 8px 12px;
  border-radius: 6px;
  font-size: 12px;
  color: #666;
  box-shadow: 0 2px 8px rgba(0,0,0,0.15);
}
</style>