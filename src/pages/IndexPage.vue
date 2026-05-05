<template>
  <q-page class="page">
    <header class="nav">
      <div class="container nav-inner">
        <a href="#" class="brand">
          <div class="brand-icon">
            <q-icon name="ac_unit" />
          </div>
          <div>
            <strong>{{ companyName }}</strong>
            <span>Licensed HVAC Service in {{ city }}</span>
          </div>
        </a>

        <nav class="nav-links">
          <button @click="scrollToSection('services')">Services</button>
          <button @click="scrollToSection('process')">Process</button>
          <button @click="scrollToSection('why-us')">Why us</button>
          <button @click="scrollToSection('reviews')">Reviews</button>
        </nav>

        <a class="nav-call" href="tel:+17135550124">
          <q-icon name="call" />
          <span>{{ phone }}</span>
        </a>
      </div>
    </header>

    <section class="hero">
      <div class="hero-noise"></div>
      <div class="hero-orb orb-one"></div>
      <div class="hero-orb orb-two"></div>

      <div class="container hero-grid">
        <div class="hero-content">
          <div class="eyebrow">
            <span></span>
            24/7 Emergency AC Repair in {{ city }}
          </div>

          <h1>
            AC broke?
            <span>We fix it today.</span>
          </h1>

          <p>
            Same-day HVAC service in {{ city }} from licensed local technicians.
            Clear pricing,
            fast arrival, and repairs done right the first time.
          </p>

          <div class="hero-actions">
            <q-btn
              unelevated
              rounded
              size="lg"
              class="primary-btn"
              icon="call"
              label="Get Help in 60 Minutes"
              :href="`tel:${phone}`"
            />

            <q-btn
              outline
              rounded
              size="lg"
              class="secondary-btn"
              label="Get Free Estimate"
              @click="scrollToSection('services')"
            />
          </div>

          <div class="live-proof">
            <span class="pulse-dot"></span>
            3 homeowners booked in the last hour
          </div>

          <div class="hero-trust">
            <div>
              <strong>4.9/5</strong>
              <span>Google rating</span>
            </div>
            <div>
              <strong>60 min</strong>
              <span>Average arrival</span>
            </div>
            <div>
              <strong>24/7</strong>
              <span>Emergency help</span>
            </div>
          </div>
        </div>

        <div class="hero-card-wrap">
          <div class="floating-badge top">
            <q-icon name="verified" />
            Licensed & insured
          </div>

          <div class="hero-card">
            <div class="card-glow"></div>

            <div class="card-top">
              <div class="card-badge">Available today</div>
              <div class="card-rating">★★★★★</div>
            </div>

            <h3>Book emergency repair</h3>
            <p>Tell us what’s wrong and we’ll send the closest technician.</p>

            <div class="issue-list">
              <div>
                <q-icon name="ac_unit" />
                <span>AC not cooling</span>
              </div>
              <div>
                <q-icon name="water_drop" />
                <span>Leaking or frozen unit</span>
              </div>
              <div>
                <q-icon name="bolt" />
                <span>System won’t turn on</span>
              </div>
            </div>

            <div class="eta-box">
              <span>Estimated arrival</span>
              <strong>Under 60 minutes</strong>
            </div>

            <div class="urgency">
              <q-icon name="timer" />
              Only 2 emergency slots left today
            </div>

            <q-btn
              unelevated
              rounded
              class="card-btn"
              icon="call"
              label="Call for immediate help"
              href="tel:+17135550124"
            />
          </div>

          <div class="floating-badge bottom">
            <q-icon name="schedule" />
            Same-day service
          </div>
        </div>
      </div>
    </section>

    <section class="trust-strip">
      <div class="container strip-grid">
        <div>
          <q-icon name="verified_user" />
          <span>Licensed & insured</span>
        </div>
        <div>
          <q-icon name="payments" />
          <span>No hidden fees</span>
        </div>
        <div>
          <q-icon name="bolt" />
          <span>Same-day service</span>
        </div>
        <div>
          <q-icon name="workspace_premium" />
          <span>10+ years experience</span>
        </div>
      </div>
    </section>

    <section id="services" class="section">
      <div class="container">
        <div class="section-heading">
          <span>Our services</span>
          <h2>Everything your home comfort system needs.</h2>
          <p>
            Fast, professional HVAC help for urgent repairs, installations,
            heating issues, and seasonal maintenance.
          </p>
        </div>

        <div class="services-grid">
          <div class="service-card featured">
            <q-icon name="ac_unit" />
            <h3>AC Repair</h3>
            <p>Quick diagnostics and repairs for cooling problems, leaks, and weak airflow.</p>
            <button @click="scrollToSection('process')">See how it works</button>
          </div>

          <div class="service-card">
            <q-icon name="home_repair_service" />
            <h3>AC Installation</h3>
            <p>Professional installation of energy-efficient cooling systems for your home.</p>
            <button @click="scrollToSection('process')">View process</button>
          </div>

          <div class="service-card">
            <q-icon name="local_fire_department" />
            <h3>Heating Repair</h3>
            <p>Reliable furnace and heating system repairs when temperatures drop.</p>
            <button @click="scrollToSection('process')">Get help</button>
          </div>

          <div class="service-card">
            <q-icon name="settings" />
            <h3>Maintenance</h3>
            <p>Seasonal tune-ups that keep your HVAC system efficient and prevent breakdowns.</p>
            <button @click="scrollToSection('process')">Book tune-up</button>
          </div>
        </div>
      </div>
    </section>

    <section id="process" class="section process-section">
      <div class="container">
        <div class="section-heading">
          <span>Simple process</span>
          <h2>From broken AC to cool home in three steps.</h2>
        </div>

        <div class="process-grid">
          <div class="process-card">
            <span>01</span>
            <q-icon name="phone_in_talk" />
            <h3>Call or request help</h3>
            <p>Tell us what’s happening and we’ll confirm availability right away.</p>
          </div>

          <div class="process-card">
            <span>02</span>
            <q-icon name="engineering" />
            <h3>Technician arrives</h3>
            <p>A licensed technician diagnoses the issue and explains your options.</p>
          </div>

          <div class="process-card">
            <span>03</span>
            <q-icon name="task_alt" />
            <h3>Approve & repair</h3>
            <p>You approve the price before work begins. No surprise fees.</p>
          </div>
        </div>
      </div>
    </section>

    <section id="why-us" class="section soft-section">
      <div class="container why-grid">
        <div>
          <div class="section-heading left">
            <span>Why homeowners choose us</span>
            <h2>Simple, honest HVAC service without the stress.</h2>
            <p>
              We make emergency HVAC repair simple: fast arrival, clear pricing,
              and respectful technicians who get the job done.
            </p>
          </div>

          <div class="benefits">
            <div>
              <q-icon name="schedule" />
              <div>
                <strong>Fast response</strong>
                <p>We prioritize emergency calls and send technicians quickly.</p>
              </div>
            </div>

            <div>
              <q-icon name="payments" />
              <div>
                <strong>Clear pricing</strong>
                <p>You approve the price before repair work begins.</p>
              </div>
            </div>

            <div>
              <q-icon name="verified" />
              <div>
                <strong>Trusted technicians</strong>
                <p>Licensed, experienced, and respectful inside your home.</p>
              </div>
            </div>
          </div>
        </div>

        <div class="quote-card">
          <div class="quote-mark">“</div>
          <div class="stars">★★★★★</div>
          <p>
            They arrived in less than an hour and had our AC running again before dinner.
            Super clear pricing and very professional.
          </p>
          <div class="review-person">
            <div>SM</div>
            <span>
              <strong>Sarah M.</strong>
              {{ city }} homeowner
            </span>
          </div>
        </div>
      </div>
    </section>

    <section id="reviews" class="section reviews-section">
      <div class="container">
        <div class="section-heading">
          <span>Customer reviews</span>
          <h2>Trusted by {{ city }} homeowners.</h2>
        </div>

        <div class="reviews-grid">
          <div class="review-card">
            <div class="review-head">
              <div class="avatar">MR</div>
              <div>
                <strong>Michael R.</strong>
                <span>Houston, TX</span>
              </div>
            </div>
            <div class="stars">★★★★★</div>
            <p>“Fast, friendly, and honest. The technician explained everything clearly.”</p>
          </div>

          <div class="review-card">
            <div class="review-head">
              <div class="avatar">JL</div>
              <div>
                <strong>Jennifer L.</strong>
                <span>Houston, TX</span>
              </div>
            </div>
            <div class="stars">★★★★★</div>
            <p>“Called at night and they still came out quickly. Great service.”</p>
          </div>

          <div class="review-card">
            <div class="review-head">
              <div class="avatar">DK</div>
              <div>
                <strong>David K.</strong>
                <span>Houston, TX</span>
              </div>
            </div>
            <div class="stars">★★★★★</div>
            <p>“No hidden fees, no pressure. Just a clean, professional repair.”</p>
          </div>
        </div>
      </div>
    </section>

    <section class="final-cta">
      <div class="container final-card">
        <div>
          <span>Need help today?</span>
          <h2>Your AC problem can be fixed today.</h2>
          <p>Call now and get fast help from a local Houston HVAC technician.</p>
        </div>

        <q-btn
          unelevated
          rounded
          size="lg"
          class="primary-btn"
          icon="call"
          label="Call Now"
          href="tel:+17135550124"
        />
      </div>
    </section>

    <a class="mobile-call" href="tel:+17135550124">
      <q-icon name="call" />
      Call Now
    </a>
  </q-page>
</template>

<script setup>
function scrollToSection(id) {
  const element = document.getElementById(id)

  if (element) {
    element.scrollIntoView({
      behavior: 'smooth',
      block: 'start'
    })
  }
}
import { useRoute } from 'vue-router'

const route = useRoute()
const companyName = route.query.name || 'Houston Rapid AC'
const city = route.query.city || 'Houston'
const phone = route.query.phone || '(713) 555-0124'
</script>

<style scoped>
.page {
  min-height: 100vh;
  background:
    radial-gradient(circle at 50% -10%, rgba(14, 165, 233, 0.18), transparent 28%),
    #f4f8fb;
  color: #102033;
  font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
}

.container {
  width: min(1180px, calc(100% - 32px));
  margin: 0 auto;
}

.nav {
  position: sticky;
  top: 0;
  z-index: 50;
  background: rgba(5, 18, 31, 0.78);
  backdrop-filter: blur(24px);
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
}

.nav-inner {
  height: 84px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 34px;
}

.brand {
  display: flex;
  align-items: center;
  gap: 14px;
  color: white;
  text-decoration: none;
  min-width: 265px;
}

.brand-icon {
  width: 56px;
  height: 56px;
  border-radius: 20px;
  display: grid;
  place-items: center;
  background:
    radial-gradient(circle at 30% 20%, #ffffff, transparent 30%),
    linear-gradient(135deg, #e0f2fe, #38bdf8);
  color: #075985;
  font-size: 28px;
  box-shadow:
    0 18px 42px rgba(14, 165, 233, 0.28),
    inset 0 1px 0 rgba(255, 255, 255, 0.8);
}

.brand strong {
  display: block;
  font-size: 18px;
  line-height: 1.1;
  letter-spacing: -0.4px;
}

.brand span {
  display: block;
  margin-top: 5px;
  font-size: 13px;
  color: rgba(255, 255, 255, 0.62);
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 7px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.055);
  border: 1px solid rgba(255, 255, 255, 0.075);
  box-shadow: inset 0 1px 0 rgba(255,255,255,0.06);
}

.nav-links button {
  appearance: none;
  border: 0;
  background: transparent;
  cursor: pointer;
  color: rgba(255, 255, 255, 0.76);
  font-weight: 850;
  padding: 11px 16px;
  border-radius: 999px;
  transition: 0.22s ease;
}

.nav-links button:hover {
  color: white;
  background: rgba(255, 255, 255, 0.1);
  transform: translateY(-1px);
}

.nav-call {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  color: white;
  text-decoration: none;
  background:
    linear-gradient(135deg, #fb923c, #f97316);
  padding: 15px 24px;
  border-radius: 999px;
  font-weight: 950;
  white-space: nowrap;
  box-shadow: 0 18px 44px rgba(249, 115, 22, 0.38);
  transition: 0.22s ease;
}

.nav-call:hover {
  transform: translateY(-2px);
  box-shadow: 0 22px 52px rgba(249, 115, 22, 0.48);
}

.hero {
  position: relative;
  overflow: hidden;
  padding: 120px 0 128px;
  background:
    radial-gradient(circle at 16% 15%, rgba(56, 189, 248, 0.32), transparent 32%),
    radial-gradient(circle at 83% 15%, rgba(249, 115, 22, 0.24), transparent 30%),
    linear-gradient(135deg, #04111f 0%, #082238 46%, #06131f 100%);
}

.hero::after {
  content: "";
  position: absolute;
  right: 0;
  top: 0;
  width: 54%;
  height: 100%;
  background:
    linear-gradient(90deg, rgba(4, 17, 31, 0.98), rgba(4, 17, 31, 0.42)),
    url("https://images.unsplash.com/photo-1581578731548-c64695cc6952?q=80&w=1400") center/cover no-repeat;
  opacity: 0.54;
  filter: saturate(0.9) contrast(1.08);
  pointer-events: none;
}

.hero::before {
  content: "";
  position: absolute;
  inset: -30%;
  background: linear-gradient(120deg, transparent 35%, rgba(255,255,255,0.045), transparent 65%);
  animation: heroShine 8s linear infinite;
  pointer-events: none;
}

@keyframes heroShine {
  0% {
    transform: translateX(-35%) rotate(8deg);
  }
  100% {
    transform: translateX(35%) rotate(8deg);
  }
}

.hero-noise {
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(255, 255, 255, 0.026) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.026) 1px, transparent 1px);
  background-size: 64px 64px;
  mask-image: linear-gradient(to bottom, black, transparent 88%);
  pointer-events: none;
}

.hero-orb {
  position: absolute;
  border-radius: 999px;
  filter: blur(48px);
  opacity: 0.48;
  pointer-events: none;
}

.orb-one {
  width: 300px;
  height: 300px;
  left: -90px;
  bottom: 14%;
  background: #0ea5e9;
}

.orb-two {
  width: 260px;
  height: 260px;
  right: 8%;
  top: 16%;
  background: #f97316;
}

.hero-grid {
  position: relative;
  z-index: 2;
  display: grid;
  grid-template-columns: 1.04fr 0.96fr;
  gap: 76px;
  align-items: center;
}

.hero-content {
  max-width: 720px;
}

.eyebrow {
  display: inline-flex;
  gap: 11px;
  align-items: center;
  background: rgba(255, 255, 255, 0.09);
  color: #bae6fd;
  border: 1px solid rgba(255, 255, 255, 0.14);
  padding: 12px 18px;
  border-radius: 999px;
  font-weight: 950;
  margin-bottom: 28px;
  box-shadow: inset 0 1px 0 rgba(255,255,255,0.08);
}

.eyebrow span,
.pulse-dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: #22c55e;
  box-shadow: 0 0 0 7px rgba(34, 197, 94, 0.14);
}

h1 {
  margin: 0 0 26px;
  font-size: clamp(54px, 6.4vw, 92px);
  line-height: 0.9;
  letter-spacing: -4px;
  color: white;
  font-weight: 950;
}

h1 span {
  display: block;
  background: linear-gradient(135deg, #e0f7ff, #7dd3fc);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.hero-content p {
  max-width: 640px;
  margin: 0 0 36px;
  color: rgba(255, 255, 255, 0.74);
  font-size: 21px;
  line-height: 1.68;
}

.hero-actions {
  display: flex;
  align-items: center;
  gap: 18px;
  flex-wrap: wrap;
  margin-bottom: 18px;
}

.primary-btn {
  background: linear-gradient(135deg, #fb923c, #f97316);
  color: white;
  font-weight: 950;
  min-height: 60px;
  padding: 0 30px;
  box-shadow: 0 20px 48px rgba(249, 115, 22, 0.38);
  transition: 0.22s ease;
  position: relative;
  overflow: hidden;
}

.primary-btn::after {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(120deg, transparent, rgba(255,255,255,0.35), transparent);
  transform: translateX(-120%);
}

.primary-btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 26px 58px rgba(249, 115, 22, 0.48);
}

.primary-btn:hover::after {
  animation: shine 0.85s ease;
}

@keyframes shine {
  100% {
    transform: translateX(120%);
  }
}

.secondary-btn {
  color: white;
  border-color: rgba(255, 255, 255, 0.38);
  background: rgba(255, 255, 255, 0.075);
  font-weight: 950;
  min-height: 60px;
  padding: 0 30px;
  backdrop-filter: blur(12px);
  transition: 0.22s ease;
}

.secondary-btn:hover {
  background: rgba(255,255,255,0.12);
  transform: translateY(-2px);
}

.live-proof {
  display: inline-flex;
  align-items: center;
  gap: 11px;
  margin: 0 0 34px;
  padding: 12px 16px;
  border-radius: 999px;
  color: #fde68a;
  background: rgba(251, 191, 36, 0.1);
  border: 1px solid rgba(251, 191, 36, 0.22);
  font-weight: 900;
}

.hero-trust {
  display: flex;
  align-items: center;
  gap: 18px;
  flex-wrap: wrap;
}

.hero-trust div {
  min-width: 142px;
  padding: 18px 18px;
  border-radius: 24px;
  background: rgba(255, 255, 255, 0.075);
  border: 1px solid rgba(255, 255, 255, 0.1);
  box-shadow: inset 0 1px 0 rgba(255,255,255,0.06);
}

.hero-trust strong {
  display: block;
  font-size: 27px;
  color: white;
  line-height: 1;
}

.hero-trust span {
  display: block;
  margin-top: 8px;
  color: rgba(255, 255, 255, 0.62);
  font-weight: 800;
}

.hero-card-wrap {
  position: relative;
}

.hero-card {
  position: relative;
  z-index: 2;
  overflow: hidden;
  padding: 34px;
  border-radius: 40px;
  background: rgba(255, 255, 255, 0.96);
  border: 1px solid rgba(255, 255, 255, 0.76);
  box-shadow:
    0 34px 100px rgba(2, 8, 23, 0.38),
    inset 0 1px 0 rgba(255,255,255,0.8);
  transition: 0.28s ease;
}

.hero-card:hover {
  transform: translateY(-8px) scale(1.01);
}

.card-glow {
  position: absolute;
  width: 220px;
  height: 220px;
  top: -90px;
  right: -70px;
  background: rgba(14, 165, 233, 0.18);
  filter: blur(12px);
  border-radius: 999px;
  pointer-events: none;
}

.floating-badge {
  position: absolute;
  z-index: 3;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 13px 16px;
  border-radius: 999px;
  background: rgba(255,255,255,0.95);
  color: #0f263a;
  font-weight: 950;
  box-shadow: 0 18px 46px rgba(2, 8, 23, 0.2);
  backdrop-filter: blur(12px);
}

.floating-badge .q-icon {
  color: #0ea5e9;
  font-size: 21px;
}

.floating-badge.top {
  top: -24px;
  right: 28px;
}

.floating-badge.bottom {
  bottom: -24px;
  left: 28px;
}

.card-top {
  position: relative;
  z-index: 2;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  margin-bottom: 22px;
}

.card-badge {
  display: inline-flex;
  background: #ecfdf5;
  color: #047857;
  border: 1px solid #bbf7d0;
  padding: 9px 14px;
  border-radius: 999px;
  font-weight: 950;
}

.card-rating,
.stars {
  color: #f59e0b;
  letter-spacing: 1px;
  font-weight: 950;
}

.hero-card h3 {
  position: relative;
  z-index: 2;
  margin: 0 0 10px;
  font-size: 35px;
  line-height: 1.06;
  color: #071827;
  letter-spacing: -1.4px;
}

.hero-card p {
  position: relative;
  z-index: 2;
  margin: 0 0 24px;
  color: #64748b;
  font-size: 16px;
  line-height: 1.65;
}

.issue-list {
  position: relative;
  z-index: 2;
  display: grid;
  gap: 13px;
  margin-bottom: 24px;
}

.issue-list div {
  display: flex;
  align-items: center;
  gap: 13px;
  background: #f8fafc;
  border: 1px solid rgba(18, 32, 51, 0.08);
  padding: 17px;
  border-radius: 20px;
  font-weight: 900;
  color: #0f263a;
  transition: 0.22s ease;
}

.issue-list div:hover {
  background: #eff8ff;
  transform: translateX(4px);
}

.issue-list .q-icon {
  color: #0877bd;
  font-size: 23px;
}

.eta-box {
  position: relative;
  z-index: 2;
  background:
    radial-gradient(circle at top right, rgba(249, 115, 22, 0.13), transparent 44%),
    linear-gradient(135deg, #eff8ff, #ffffff);
  border: 1px solid #d8eefc;
  border-radius: 26px;
  padding: 22px;
  margin-bottom: 14px;
}

.eta-box span {
  display: block;
  color: #64748b;
  margin-bottom: 6px;
}

.eta-box strong {
  display: block;
  color: #075985;
  font-size: 31px;
  line-height: 1.1;
}

.urgency {
  position: relative;
  z-index: 2;
  display: flex;
  align-items: center;
  gap: 7px;
  margin-bottom: 18px;
  color: #dc2626;
  font-weight: 950;
}

.card-btn {
  position: relative;
  z-index: 2;
  width: 100%;
  min-height: 56px;
  background: #071827;
  color: white;
  font-weight: 950;
  box-shadow: 0 18px 42px rgba(7, 24, 39, 0.24);
}

.trust-strip {
  background: #f4f8fb;
  padding: 38px 0 0;
}

.strip-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
}

.strip-grid div {
  display: flex;
  align-items: center;
  gap: 12px;
  background: white;
  padding: 22px;
  border-radius: 26px;
  font-weight: 950;
  color: #071827;
  box-shadow: 0 14px 42px rgba(15, 23, 42, 0.07);
  border: 1px solid rgba(15, 23, 42, 0.05);
  transition: 0.22s ease;
}

.strip-grid div:hover {
  transform: translateY(-4px);
  box-shadow: 0 20px 58px rgba(15, 23, 42, 0.1);
}

.strip-grid .q-icon {
  color: #f97316;
  font-size: 24px;
}

.section {
  padding: 98px 0;
  background: #f4f8fb;
}

.section-heading {
  text-align: center;
  max-width: 760px;
  margin: 0 auto 48px;
}

.section-heading.left {
  text-align: left;
  margin-left: 0;
}

.section-heading span,
.final-card span {
  color: #0877bd;
  font-weight: 950;
  margin-bottom: 12px;
  display: inline-block;
}

.section-heading h2,
.final-card h2 {
  margin: 0;
  color: #071827;
  font-size: clamp(36px, 4vw, 56px);
  line-height: 1.02;
  letter-spacing: -2.2px;
}

.section-heading p {
  margin: 18px auto 0;
  color: #64748b;
  font-size: 18px;
  line-height: 1.65;
}

.section-heading.left p {
  margin-left: 0;
}

.services-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 22px;
}

.service-card,
.review-card,
.quote-card,
.process-card {
  position: relative;
  background: rgba(255, 255, 255, 0.98);
  border: 1px solid rgba(15, 23, 42, 0.06);
  border-radius: 32px;
  padding: 30px;
  box-shadow: 0 18px 55px rgba(15, 23, 42, 0.07);
  transition: 0.24s ease;
  overflow: hidden;
}

.service-card::before,
.review-card::before,
.process-card::before {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(14,165,233,0.1), transparent 45%, rgba(249,115,22,0.08));
  opacity: 0;
  transition: 0.24s ease;
  pointer-events: none;
}

.service-card:hover,
.review-card:hover,
.process-card:hover {
  transform: translateY(-7px);
  box-shadow: 0 26px 74px rgba(15, 23, 42, 0.12);
}

.service-card:hover::before,
.review-card:hover::before,
.process-card:hover::before {
  opacity: 1;
}

.service-card.featured {
  background:
    radial-gradient(circle at top right, rgba(14, 165, 233, 0.18), transparent 42%),
    white;
}

.service-card .q-icon,
.process-card .q-icon {
  width: 62px;
  height: 62px;
  border-radius: 22px;
  display: grid;
  place-items: center;
  background: #e0f2fe;
  color: #075985;
  font-size: 31px;
  margin-bottom: 22px;
}

.service-card h3,
.process-card h3 {
  margin: 0 0 12px;
  color: #071827;
  font-size: 23px;
  letter-spacing: -0.5px;
}

.service-card p,
.review-card p,
.benefits p,
.final-card p,
.process-card p {
  margin: 0;
  color: #64748b;
  line-height: 1.68;
}

.service-card button {
  margin-top: 22px;
  border: 0;
  background: rgba(14, 165, 233, 0.1);
  color: #075985;
  font-weight: 950;
  padding: 11px 14px;
  border-radius: 999px;
  cursor: pointer;
  transition: 0.22s ease;
}

.service-card button:hover {
  background: #075985;
  color: white;
}

.process-section {
  background:
    radial-gradient(circle at 20% 10%, rgba(14, 165, 233, 0.11), transparent 30%),
    #eef6fb;
}

.process-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 22px;
}

.process-card span {
  position: absolute;
  top: 24px;
  right: 28px;
  font-size: 42px;
  font-weight: 950;
  color: rgba(7, 24, 39, 0.07);
  letter-spacing: -2px;
}

.soft-section {
  background:
    radial-gradient(circle at 15% 25%, rgba(14, 165, 233, 0.12), transparent 28%),
    #eaf3fa;
}

.why-grid {
  display: grid;
  grid-template-columns: 1.03fr 0.97fr;
  gap: 54px;
  align-items: center;
}

.benefits {
  display: grid;
  gap: 18px;
}

.benefits > div {
  display: flex;
  gap: 18px;
  background: white;
  border-radius: 28px;
  padding: 24px;
  border: 1px solid rgba(18, 32, 51, 0.07);
  box-shadow: 0 14px 42px rgba(15, 23, 42, 0.055);
  transition: 0.22s ease;
}

.benefits > div:hover {
  transform: translateX(5px);
  box-shadow: 0 18px 52px rgba(15, 23, 42, 0.08);
}

.benefits .q-icon {
  font-size: 30px;
  color: #f97316;
  margin-top: 2px;
}

.benefits strong {
  display: block;
  color: #071827;
  font-size: 19px;
  margin-bottom: 5px;
}

.quote-card {
  padding: 42px;
  background:
    radial-gradient(circle at top right, rgba(249, 115, 22, 0.14), transparent 35%),
    white;
}

.quote-mark {
  position: absolute;
  top: 18px;
  right: 34px;
  color: rgba(14, 165, 233, 0.12);
  font-size: 110px;
  font-weight: 950;
  line-height: 1;
}

.stars {
  margin-bottom: 18px;
}

.quote-card p {
  position: relative;
  z-index: 2;
  color: #26364c;
  font-size: 24px;
  line-height: 1.6;
  margin: 0 0 28px;
}

.review-person {
  display: flex;
  align-items: center;
  gap: 14px;
}

.review-person > div,
.avatar {
  width: 48px;
  height: 48px;
  border-radius: 16px;
  display: grid;
  place-items: center;
  background: linear-gradient(135deg, #0ea5e9, #075985);
  color: white;
  font-weight: 950;
  box-shadow: 0 12px 28px rgba(14, 165, 233, 0.22);
}

.review-person span,
.review-head span {
  display: block;
  color: #64748b;
  margin-top: 3px;
}

.review-person strong,
.review-head strong {
  display: block;
  color: #071827;
}

.reviews-section {
  background: #f4f8fb;
}

.reviews-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 22px;
}

.review-head {
  display: flex;
  align-items: center;
  gap: 14px;
  margin-bottom: 18px;
}

.review-card p {
  margin-top: 18px;
  font-size: 17px;
}

.final-cta {
  padding: 24px 0 106px;
  background: #f4f8fb;
}

.final-card {
  position: relative;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 34px;
  background:
    radial-gradient(circle at 88% 12%, rgba(249, 115, 22, 0.3), transparent 30%),
    radial-gradient(circle at 10% 80%, rgba(14, 165, 233, 0.18), transparent 30%),
    #071827;
  border-radius: 40px;
  padding: 54px;
  color: white;
  box-shadow: 0 34px 100px rgba(4, 13, 22, 0.24);
}

.final-card::before {
  content: "";
  position: absolute;
  inset: -30%;
  background: linear-gradient(120deg, transparent 35%, rgba(255,255,255,0.08), transparent 65%);
  animation: heroShine 9s linear infinite;
}

.final-card > * {
  position: relative;
  z-index: 2;
}

.final-card h2 {
  color: white;
}

.final-card p {
  color: rgba(255, 255, 255, 0.72);
  margin-top: 14px;
  font-size: 18px;
}

.mobile-call {
  display: none;
}

@media (max-width: 1020px) {
  .nav-links {
    display: none;
  }

  .hero {
    padding: 84px 0 98px;
  }

  .hero::after {
    width: 100%;
    opacity: 0.2;
  }

  .hero-grid,
  .why-grid {
    grid-template-columns: 1fr;
  }

  .hero-card-wrap {
    max-width: 640px;
  }

  .services-grid,
  .strip-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .process-grid,
  .reviews-grid {
    grid-template-columns: 1fr;
  }

  .final-card {
    flex-direction: column;
    align-items: flex-start;
  }
}

@media (max-width: 680px) {
  .container {
    width: min(100% - 24px, 1180px);
  }

  .nav-inner {
    height: 74px;
  }

  .brand {
    min-width: auto;
  }

  .brand-icon {
    width: 48px;
    height: 48px;
    border-radius: 17px;
  }

  .brand span,
  .nav-call {
    display: none;
  }

  .hero {
    padding: 58px 0 74px;
  }

  h1 {
    font-size: clamp(44px, 13vw, 62px);
    letter-spacing: -2.6px;
  }

  .hero-content p {
    font-size: 17px;
  }

  .hero-actions {
    gap: 14px;
  }

  .hero-actions .q-btn {
    width: 100%;
  }

  .live-proof {
    width: 100%;
    justify-content: center;
    text-align: center;
    border-radius: 22px;
  }

  .hero-trust {
    display: grid;
    grid-template-columns: 1fr;
  }

  .hero-trust div {
    min-width: auto;
  }

  .floating-badge {
    display: none;
  }

  .hero-card {
    border-radius: 30px;
    padding: 24px;
  }

  .hero-card h3 {
    font-size: 28px;
  }

  .services-grid,
  .strip-grid {
    grid-template-columns: 1fr;
  }

  .section {
    padding: 70px 0;
  }

  .section-heading {
    text-align: left;
  }

  .section-heading p {
    margin-left: 0;
  }

  .section-heading h2,
  .final-card h2 {
    letter-spacing: -1.4px;
  }

  .quote-card,
  .final-card,
  .service-card,
  .review-card,
  .process-card {
    border-radius: 28px;
    padding: 28px;
  }

  .quote-card p {
    font-size: 20px;
  }

  .mobile-call {
    position: fixed;
    left: 16px;
    right: 16px;
    bottom: 16px;
    z-index: 80;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
    background: linear-gradient(135deg, #fb923c, #f97316);
    color: white;
    text-decoration: none;
    font-weight: 950;
    padding: 16px;
    border-radius: 999px;
    box-shadow: 0 18px 40px rgba(249, 115, 22, 0.38);
  }
}
</style>