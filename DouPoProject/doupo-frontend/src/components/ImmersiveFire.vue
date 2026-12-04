<template>
  <Teleport to="body">
    <transition name="immfade">
      <div v-if="show" class="imm" :style="fireStyle" @click="close">
        <div class="bg"></div>
        <div class="grain"></div>
        <canvas ref="cv" class="fx"></canvas>

        <button class="sound" @click.stop="toggleSound" :title="muted ? '开启音效' : '静音'">
          <span class="spk" :class="{ off: muted }"></span>
          <span class="sound-txt">{{ muted ? '已静音' : '音效开' }}</span>
        </button>

        <header class="top">
          <div class="eyebrow"><i></i><span>异火图鉴 · 观火</span><i></i></div>
          <div class="rank" v-if="item.rankNo > 0">异火榜 第 {{ item.rankNo }} 位 <b>·</b> {{ item.grade }}</div>
          <div class="rank" v-else>{{ item.grade }} <b>·</b> {{ item.category }}</div>
        </header>

        <section class="stage">
          <div class="relic">
            <div class="relic-aura"></div>
            <div class="relic-ring ring-outer"></div>
            <div class="relic-ring ring-inner"></div>
            <div class="relic-frame">
              <img v-if="art && artOk" :src="art" :alt="item.name" @error="artOk = false" />
              <div v-else class="relic-fallback"><span>🔥</span><em>{{ item.name }}</em></div>
              <div class="relic-shade"></div>
            </div>
            <i class="corner tl"></i><i class="corner tr"></i>
            <i class="corner bl"></i><i class="corner br"></i>
          </div>
        </section>

        <footer class="bottom">
          <div class="plaque">
            <h1 class="name">{{ item.name }}</h1>
            <div class="divider"><i></i><span>✦</span><i></i></div>
            <p class="quote">{{ quote }}</p>
            <p class="tip">轻触任意处 · 或按 ESC 离火</p>
          </div>
        </footer>
      </div>
    </transition>
  </Teleport>
</template>

<script>
import { colorOf } from '../theme'
import { artOf } from '../art'

export default {
  name: 'ImmersiveFire',
  props: {
    show: { type: Boolean, default: false },
    item: { type: Object, default: () => ({}) }
  },
  emits: ['close'],
  data() {
    return {
      muted: false,
      artOk: true,
      particles: [],
      raf: 0,
      w: 0,
      h: 0,
      dpr: 1,
      audioCtx: null,
      noiseGain: null,
      crackTimer: null,
      sprites: null,
      last: 0
    }
  },
  computed: {
    color() {
      return colorOf(this.item && this.item.color)
    },
    art() {
      return artOf(this.item)
    },
    fireStyle() {
      return {
        '--fire': this.color.hex,
        '--fire-d': this.color.dim,
        '--fire-rgb': this.color.rgb
      }
    },
    quote() {
      return this.item.quote || this.item.formDesc || '天地灵物，焚尽八荒，得之者可将山河化为灰烬。'
    }
  },
  watch: {
    show(v) {
      if (v) {
        this.artOk = true
        this.enter()
      } else this.leave()
    }
  },
  beforeUnmount() {
    this.leave()
  },
  methods: {
    enter() {
      this.$nextTick(() => {
        this.initCanvas()
        this.initAudio()
        this.loop(0)
      })
      document.addEventListener('keydown', this.onKey)
      this._prevOverflow = document.body.style.overflow
      document.body.style.overflow = 'hidden'
    },
    leave() {
      cancelAnimationFrame(this.raf)
      this.raf = 0
      document.removeEventListener('keydown', this.onKey)
      if (this._prevOverflow !== undefined) document.body.style.overflow = this._prevOverflow
      this.stopAudio()
      this.particles = []
    },
    onKey(e) {
      if (e.key === 'Escape') this.close()
    },
    close() {
      this.$emit('close')
    },
    toggleSound() {
      this.muted = !this.muted
      if (this.noiseGain && this.audioCtx) {
        const t = this.audioCtx.currentTime
        this.noiseGain.gain.cancelScheduledValues(t)
        this.noiseGain.gain.linearRampToValueAtTime(this.muted ? 0 : 0.16, t + 0.15)
      }
    },

    /* ---------- Canvas 火焰粒子 ---------- */
    initCanvas() {
      const cv = this.$refs.cv
      if (!cv) return
      this.sprites = null
      const resize = () => {
        this.dpr = Math.min(2, window.devicePixelRatio || 1)
        this.w = window.innerWidth
        this.h = window.innerHeight
        cv.width = this.w * this.dpr
        cv.height = this.h * this.dpr
        cv.style.width = this.w + 'px'
        cv.style.height = this.h + 'px'
        this.ctx = cv.getContext('2d')
        this.ctx.setTransform(this.dpr, 0, 0, this.dpr, 0, 0)
        if (!this.sprites) this.sprites = this.makeSprites()
      }
      resize()
      this._resize = resize
      window.addEventListener('resize', resize)
      this.particles = []
      const n = Math.min(130, Math.round(this.w / 9))
      for (let i = 0; i < n; i++) this.particles.push(this.spawn(true))
    },
    makeSprites() {
      const make = (rgb, hot) => {
        const c = document.createElement('canvas')
        c.width = c.height = 64
        const g = c.getContext('2d')
        const grd = g.createRadialGradient(32, 32, 0, 32, 32, 32)
        if (hot) {
          grd.addColorStop(0, 'rgba(255,255,250,1)')
          grd.addColorStop(0.28, 'rgba(255,240,205,0.92)')
          grd.addColorStop(0.6, `rgba(${rgb},0.55)`)
        } else {
          grd.addColorStop(0, `rgba(255,255,235,0.95)`)
          grd.addColorStop(0.25, `rgba(${rgb},0.9)`)
          grd.addColorStop(1, `rgba(${rgb},0)`)
        }
        g.fillStyle = grd
        g.fillRect(0, 0, 64, 64)
        return c
      }
      return { hot: make(this.color.rgb, true), main: make(this.color.rgb, false) }
    },
    spawn(init) {
      const spark = Math.random() < 0.18
      const cx = this.w / 2
      const baseY = this.h * 0.82
      const life = spark ? 70 + Math.random() * 110 : 52 + Math.random() * 72
      return {
        spark,
        x: cx + (Math.random() - 0.5) * (spark ? 100 : Math.max(50, this.w * 0.05)),
        y: init ? baseY - Math.random() * this.h * 0.42 : baseY + Math.random() * 16,
        vx: spark ? (Math.random() - 0.5) * 1.8 : (Math.random() - 0.5) * 0.5,
        vy: spark ? -(1.2 + Math.random() * 2.6) : -(0.8 + Math.random() * 1.8),
        life: init ? Math.random() * life * 0.8 : 0,
        max: life,
        r: spark ? 1 + Math.random() * 2 : 6 + Math.random() * 14,
        ph: Math.random() * Math.PI * 2,
        ws: 0.02 + Math.random() * 0.05
      }
    },
    loop() {
      if (!this.show || !this.ctx) return
      const ctx = this.ctx
      ctx.clearRect(0, 0, this.w, this.h)
      ctx.globalCompositeOperation = 'lighter'
      const list = this.particles
      for (let i = 0; i < list.length; i++) {
        let p = list[i]
        p.life += 1
        p.ph += p.ws
        p.x += p.vx + Math.sin(p.ph) * (p.spark ? 0.7 : 0.45)
        p.y += p.vy
        p.vy *= 0.992
        if (!p.spark) p.vx *= 0.99
        const t = p.life / p.max
        if (t >= 1 || p.y < -40) {
          list[i] = this.spawn(false)
          continue
        }
        const fade = p.spark ? Math.min(1, (1 - t) * 1.6) : Math.sin(Math.min(1, t * 1.15) * Math.PI) * (1 - t * 0.35)
        const size = p.spark ? p.r * (1 - t * 0.5) : p.r * (0.55 + (1 - t) * 0.75)
        ctx.globalAlpha = Math.max(0, fade) * (p.spark ? 0.72 : 0.42)
        const sprite = t < 0.24 ? this.sprites.hot : this.sprites.main
        ctx.drawImage(sprite, p.x - size, p.y - size, size * 2, size * 2)
      }
      ctx.globalAlpha = 1
      ctx.globalCompositeOperation = 'source-over'
      this.raf = requestAnimationFrame(this.loop)
    },

    /* ---------- Web Audio 实时合成燃烧声 ---------- */
    initAudio() {
      try {
        const AC = window.AudioContext || window.webkitAudioContext
        if (!AC) return
        const ctx = new AC()
        this.audioCtx = ctx
        ctx.resume && ctx.resume()

        const sec = 2
        const buf = ctx.createBuffer(1, ctx.sampleRate * sec, ctx.sampleRate)
        const d = buf.getChannelData(0)
        let last = 0
        for (let i = 0; i < d.length; i++) {
          const white = Math.random() * 2 - 1
          last = (last + 0.02 * white) / 1.02
          d[i] = last * 3.2
        }
        const src = ctx.createBufferSource()
        src.buffer = buf
        src.loop = true
        const lp = ctx.createBiquadFilter()
        lp.type = 'lowpass'
        lp.frequency.value = 560
        const hp = ctx.createBiquadFilter()
        hp.type = 'highpass'
        hp.frequency.value = 60
        const gain = ctx.createGain()
        gain.gain.value = 0
        src.connect(hp).connect(lp).connect(gain).connect(ctx.destination)
        src.start()
        this.noiseGain = gain
        if (!this.muted) gain.gain.linearRampToValueAtTime(0.16, ctx.currentTime + 1.1)

        this.boom()
        this.scheduleCrackle()
      } catch (e) { /* 音频不可用时静默降级 */ }
    },
    boom() {
      const ctx = this.audioCtx
      if (!ctx || this.muted) return
      try {
        const dur = 1.1
        const buf = ctx.createBuffer(1, ctx.sampleRate * dur, ctx.sampleRate)
        const d = buf.getChannelData(0)
        for (let i = 0; i < d.length; i++) d[i] = Math.random() * 2 - 1
        const src = ctx.createBufferSource()
        src.buffer = buf
        const lp = ctx.createBiquadFilter()
        lp.type = 'lowpass'
        lp.frequency.setValueAtTime(1400, ctx.currentTime)
        lp.frequency.exponentialRampToValueAtTime(120, ctx.currentTime + dur)
        const g = ctx.createGain()
        g.gain.setValueAtTime(0.0001, ctx.currentTime)
        g.gain.exponentialRampToValueAtTime(0.5, ctx.currentTime + 0.06)
        g.gain.exponentialRampToValueAtTime(0.0001, ctx.currentTime + dur)
        src.connect(lp).connect(g).connect(ctx.destination)
        src.start()
      } catch (e) { /* ignore */ }
    },
    scheduleCrackle() {
      const tick = () => {
        if (!this.audioCtx) return
        if (!this.muted) this.crackle()
        this.crackTimer = setTimeout(tick, 90 + Math.random() * 420)
      }
      this.crackTimer = setTimeout(tick, 260)
    },
    crackle() {
      const ctx = this.audioCtx
      try {
        const dur = 0.02 + Math.random() * 0.07
        const buf = ctx.createBuffer(1, Math.ceil(ctx.sampleRate * dur), ctx.sampleRate)
        const d = buf.getChannelData(0)
        for (let i = 0; i < d.length; i++) d[i] = (Math.random() * 2 - 1) * (1 - i / d.length)
        const src = ctx.createBufferSource()
        src.buffer = buf
        const bp = ctx.createBiquadFilter()
        bp.type = 'bandpass'
        bp.frequency.value = 700 + Math.random() * 2600
        bp.Q.value = 0.8
        const g = ctx.createGain()
        g.gain.value = 0.04 + Math.random() * 0.13
        src.connect(bp).connect(g).connect(ctx.destination)
        src.start()
      } catch (e) { /* ignore */ }
    },
    stopAudio() {
      clearTimeout(this.crackTimer)
      this.crackTimer = null
      if (this.noiseGain && this.audioCtx) {
        try {
          const t = this.audioCtx.currentTime
          this.noiseGain.gain.cancelScheduledValues(t)
          this.noiseGain.gain.setValueAtTime(this.noiseGain.gain.value, t)
          this.noiseGain.gain.linearRampToValueAtTime(0, t + 0.25)
        } catch (e) { /* ignore */ }
      }
      const ctx = this.audioCtx
      this.audioCtx = null
      this.noiseGain = null
      if (ctx) setTimeout(() => { try { ctx.close() } catch (e) {} }, 320)
    }
  }
}
</script>

<style scoped>
.imm {
  position: fixed; inset: 0; z-index: 9999; overflow: hidden; cursor: pointer;
  color: #fff; user-select: none;
  font-family: var(--font-sans, system-ui, sans-serif);
  background: #050406;
}
.bg {
  position: absolute; inset: 0;
  background:
    radial-gradient(ellipse 58% 52% at 50% 40%, rgba(var(--fire-rgb), .17), transparent 72%),
    radial-gradient(ellipse 70% 40% at 50% 100%, rgba(var(--fire-rgb), .11), transparent 68%),
    linear-gradient(180deg, #06070a 0%, #0a0809 46%, #050405 100%);
}
.bg::after {
  content: ""; position: absolute; inset: 0;
  background: radial-gradient(ellipse at 50% 45%, transparent 42%, rgba(0,0,0,.72) 100%);
}
.grain {
  position: absolute; inset: -50%; pointer-events: none; opacity: .045; z-index: 1;
  background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='120' height='120'><filter id='n'><feTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='2'/></filter><rect width='100%25' height='100%25' filter='url(%23n)'/></svg>");
  animation: grain 1.2s steps(3) infinite;
}
@keyframes grain { 0%{transform:translate(0,0)} 33%{transform:translate(-3%,2%)} 66%{transform:translate(2%,-3%)} 100%{transform:translate(0,0)} }

.fx { position: absolute; inset: 0; pointer-events: none; z-index: 2; }

.sound {
  position: absolute; top: 20px; right: 24px; z-index: 6; cursor: pointer;
  display: flex; align-items: center; gap: 8px; height: 32px; padding: 0 13px;
  border-radius: 18px; color: rgba(255,255,255,.66); font-size: 11px; letter-spacing: 1px;
  background: rgba(255,255,255,.05); border: 1px solid rgba(var(--fire-rgb),.28);
  transition: .2s;
}
.sound:hover { color: #fff; border-color: rgba(var(--fire-rgb),.72); background: rgba(var(--fire-rgb),.12); }
.sound-txt { opacity: .82; }
.spk { width: 12px; height: 12px; position: relative; display: inline-block; }
.spk::before { content:""; position:absolute; left:0; top:4px; width:0; height:0;
  border-top:4px solid transparent; border-bottom:4px solid transparent; border-right:6px solid currentColor; }
.spk::after { content:""; position:absolute; left:6px; top:2px; width:6px; height:8px;
  border-right:2px solid currentColor; border-radius:0 50% 50% 0; opacity:.9; }
.spk.off::after { opacity:.25; }

.top {
  position: absolute; top: clamp(20px, 4vh, 46px); left: 0; right: 0;
  text-align: center; z-index: 5; animation: fadeDown 1s .25s ease both;
}
.eyebrow {
  display: flex; align-items: center; justify-content: center; gap: 16px;
  font-size: 11px; letter-spacing: 6px; color: rgba(var(--fire-rgb), .9);
}
.eyebrow i { display: block; width: 48px; height: 1px;
  background: linear-gradient(90deg, transparent, rgba(var(--fire-rgb), .75)); }
.eyebrow i:last-child { background: linear-gradient(90deg, rgba(var(--fire-rgb), .75), transparent); }
.rank { margin-top: 10px; font-size: 12px; letter-spacing: 3px; color: rgba(255,255,255,.46); }
.rank b { margin: 0 6px; font-weight: 400; color: rgba(var(--fire-rgb), .8); }

.stage {
  position: absolute; inset: 0; z-index: 3;
  display: flex; align-items: center; justify-content: center;
  padding: 11vh 20px 17vh;
}
.relic {
  position: relative; width: min(42vw, 430px); aspect-ratio: 1 / 1.08;
  max-height: 58vh; animation: reveal 1s cubic-bezier(.16,.8,.3,1) .1s both;
}
.relic-aura {
  position: absolute; inset: -24%; pointer-events: none;
  background: radial-gradient(circle, rgba(var(--fire-rgb), .26), transparent 62%);
  filter: blur(26px); animation: breathe 4s ease-in-out infinite;
}
.relic-ring { position: absolute; pointer-events: none; border-radius: 50%; border: 1px solid rgba(var(--fire-rgb), .16); }
.ring-outer { inset: -9%; animation: spin 30s linear infinite; }
.ring-inner { inset: -3%; border-color: rgba(var(--fire-rgb), .3); animation: spin 22s linear infinite reverse; }
.relic-frame {
  position: absolute; inset: 14px; overflow: hidden;
  border-radius: 44% 44% 8px 8px / 12% 12% 8px 8px;
  border: 1px solid rgba(var(--fire-rgb), .5);
  background: #0b0a09;
  box-shadow:
    0 0 0 5px rgba(255,255,255,.025),
    inset 0 0 70px rgba(0,0,0,.75),
    0 26px 80px rgba(0,0,0,.8),
    0 0 64px rgba(var(--fire-rgb), .16);
}
.relic-frame img { display: block; width: 100%; height: 100%; object-fit: cover; object-position: center 28%;
  filter: saturate(1.08) contrast(1.06); }
.relic-shade { position: absolute; inset: 0; pointer-events: none;
  background: linear-gradient(180deg, transparent 52%, rgba(0,0,0,.6) 100%); }
.relic-fallback { position: absolute; inset: 0; display: flex; flex-direction: column;
  align-items: center; justify-content: center; gap: 12px;
  background: radial-gradient(circle at 50% 60%, rgba(var(--fire-rgb),.28), transparent 70%); }
.relic-fallback span { font-size: 54px; filter: drop-shadow(0 0 22px rgba(var(--fire-rgb),.8)); }
.relic-fallback em { font-style: normal; font-size: 16px; letter-spacing: 6px; color: rgba(255,255,255,.8); }
.corner { position: absolute; width: 16px; height: 16px; border-style: solid; border-color: rgba(var(--fire-rgb), .7); }
.corner.tl { left: -7px; top: -7px; border-width: 1px 0 0 1px; }
.corner.tr { right: -7px; top: -7px; border-width: 1px 1px 0 0; }
.corner.bl { left: -7px; bottom: -7px; border-width: 0 0 1px 1px; }
.corner.br { right: -7px; bottom: -7px; border-width: 0 1px 1px 0; }

.bottom {
  position: absolute; left: 0; right: 0; bottom: clamp(10px, 2.5vh, 28px); z-index: 5;
  display: flex; justify-content: center; padding: 0 20px;
  animation: fadeUp 1.1s .45s ease both;
}
.plaque {
  width: min(92vw, 620px); text-align: center; padding: 10px 24px 8px;
  border-top: 1px solid rgba(var(--fire-rgb), .26); border-radius: 12px;
  background: linear-gradient(180deg, rgba(8,8,10,.04), rgba(6,5,6,.76));
  backdrop-filter: blur(6px);
}
.name {
  margin: 0; font-family: "STKaiti", "KaiTi", "Songti SC", serif;
  font-size: clamp(24px, 3.4vw, 42px); font-weight: 500; letter-spacing: 10px;
  color: #fff6e6; text-shadow: 0 0 26px rgba(var(--fire-rgb), .6);
}
.divider { margin: 10px auto 8px; display: flex; align-items: center; justify-content: center; gap: 12px;
  color: rgba(var(--fire-rgb), .8); }
.divider i { display: block; width: 60px; height: 1px;
  background: linear-gradient(90deg, transparent, rgba(var(--fire-rgb), .55)); }
.divider i:last-child { background: linear-gradient(90deg, rgba(var(--fire-rgb), .55), transparent); }
.divider span { font-size: 11px; }
.quote { margin: 0 auto; max-width: 560px; font-size: clamp(12px, 1.4vw, 14px); line-height: 1.7;
  letter-spacing: 2px; color: rgba(255,255,255,.66); }
.tip { margin-top: 8px; font-size: 10px; letter-spacing: 2px; color: rgba(255,255,255,.3); }

@keyframes reveal { from { opacity: 0; transform: translateY(18px) scale(.94); filter: blur(10px); } to { opacity: 1; transform: none; filter: none; } }
@keyframes spin { to { transform: rotate(360deg); } }
@keyframes breathe { 0%,100% { opacity: .65; transform: scale(1); } 50% { opacity: 1; transform: scale(1.08); } }
@keyframes fadeDown { from { opacity: 0; transform: translateY(-12px); } to { opacity: 1; transform: none; } }
@keyframes fadeUp { from { opacity: 0; transform: translateY(16px); } to { opacity: 1; transform: none; } }

.immfade-enter-active, .immfade-leave-active { transition: opacity .5s ease; }
.immfade-enter-from, .immfade-leave-to { opacity: 0; }

@media (max-width: 640px) {
  .stage { padding: 10vh 16px 20vh; }
  .relic { width: 74vw; }
  .eyebrow { letter-spacing: 4px; }
  .name { letter-spacing: 6px; }
}
@media (prefers-reduced-motion: reduce) {
  .grain, .relic, .relic-aura, .ring-outer, .ring-inner, .top, .bottom { animation: none !important; }
}
</style>
