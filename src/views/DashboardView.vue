<script setup>
import { ref, computed } from 'vue'
import StatCard from '../components/StatCard.vue'
import DataState from '../components/DataState.vue'
import { getDashboard } from '../services/api'
import { useFetch } from '../composables/useFetch'
import '../assets/styles/dashboard.css'

const { data, loading, error, load } = useFetch(getDashboard)

const showWithdrawModal = ref(false)
const withdrawAmount = ref('')
const withdrawMethod = ref('Bank')
const destinationName = ref('')
const destinationNumber = ref('')
const withdrawError = ref('')
const withdrawSuccess = ref(false)

const formatCurrency = (value) =>
  new Intl.NumberFormat('id-ID', {
    style: 'currency',
    currency: 'IDR',
    maximumFractionDigits: 0
  }).format(value)

const formatStat = (stat) => {
  if (stat.format === 'currency') {
    return formatCurrency(stat.value)
  }

  if (stat.format === 'percent') {
    return `${Number(stat.value).toLocaleString('id-ID', {
      minimumFractionDigits: 1,
      maximumFractionDigits: 1
    })}%`
  }

  return String(stat.value ?? 'Belum tersedia')
}

const withdrawFee = computed(() =>
  Number(data.value?.balance?.withdrawFee ?? 0)
)

const maxWithdrawAmount = computed(() =>
  Math.max(
    0,
    Number(data.value?.balance?.amount ?? 0) - withdrawFee.value
  )
)

const totalWithdrawal = computed(() =>
  Number(withdrawAmount.value || 0) + withdrawFee.value
)

const openWithdrawModal = () => {
  withdrawAmount.value = ''
  withdrawMethod.value = 'Bank'
  destinationName.value = ''
  destinationNumber.value = ''
  withdrawError.value = ''
  withdrawSuccess.value = false
  showWithdrawModal.value = true
}

const closeWithdrawModal = () => {
  showWithdrawModal.value = false
}

const submitWithdrawal = () => {
  const amount = Number(withdrawAmount.value)
  const balance = Number(data.value?.balance?.amount ?? 0)

  withdrawError.value = ''

  if (!Number.isFinite(amount) || amount <= 0) {
    withdrawError.value = 'Masukkan nominal penarikan yang valid.'
    return
  }

  if (amount + withdrawFee.value > balance) {
    withdrawError.value = 'Saldo tidak mencukupi untuk nominal dan biaya penarikan.'
    return
  }

  if (!destinationName.value.trim() || !destinationNumber.value.trim()) {
    withdrawError.value = 'Lengkapi nama penerima dan nomor tujuan.'
    return
  }

  withdrawSuccess.value = true
}
</script>

<template>
  <DataState :loading="loading" :error="error" @retry="load">
    <div v-if="data" class="dashboard-content">
      <section class="section" aria-labelledby="account-title">
        <h1 id="account-title" class="section-title">
          RINGKASAN AKUN
        </h1>

        <article class="balance-card">
          <div class="balance-copy">
            <p class="card-kicker">Saldo Aktif</p>

            <p class="balance-caption">
              Saldo yang tersedia untuk ditarik
            </p>

            <p class="balance-amount">
              {{ formatCurrency(data.balance.amount) }}
            </p>
          </div>

          <div class="balance-actions">
            <button
              class="withdraw-button"
              type="button"
              @click="openWithdrawModal"
            >
              Tarik Dana <span aria-hidden="true">→</span>
            </button>

            <p class="withdraw-fee">
              Biaya tarik {{ formatCurrency(data.balance.withdrawFee) }}
            </p>
          </div>
        </article>
      </section>

      <section
        class="section transactions-section"
        aria-labelledby="transactions-title"
      >
        <h2 id="transactions-title" class="section-title">
          RINGKASAN TRANSAKSI
        </h2>

        <div class="stats-grid">
          <StatCard
            v-for="stat in data.stats"
            :key="stat.title"
            :title="stat.title"
            :subtitle="stat.subtitle"
            :value="formatStat(stat)"
            :progress="stat.format === 'percent' ? Number(stat.value) : null"
          />
        </div>
      </section>

      <Teleport to="body">
        <div
          v-if="showWithdrawModal"
          class="withdraw-overlay"
          @click.self="closeWithdrawModal"
        >
          <section
            class="withdraw-modal"
            role="dialog"
            aria-modal="true"
            aria-labelledby="withdraw-modal-title"
          >
            <div class="withdraw-modal-header">
              <div>
                <h2 id="withdraw-modal-title">
                  Tarik Dana
                </h2>

                <p>
                  Ajukan penarikan saldo merchant Anda.
                </p>
              </div>

              <button
                class="withdraw-close"
                type="button"
                aria-label="Tutup"
                @click="closeWithdrawModal"
              >
                &times;
              </button>
            </div>

            <div v-if="withdrawSuccess" class="withdraw-success">
              <div class="withdraw-success-icon" aria-hidden="true">
                ✓
              </div>

              <h3>Pengajuan Penarikan Berhasil</h3>

              <p>
                Pengajuan penarikan sebesar
                <strong>
                  {{ formatCurrency(Number(withdrawAmount)) }}
                </strong>
                melalui {{ withdrawMethod }} telah berhasil dibuat.
              </p>

              <p class="withdraw-simulation-note">
                Pengajuan belum dikirim ke sistem pencairan.
                Saldo Anda belum berubah.
              </p>

              <button
                class="withdraw-submit"
                type="button"
                @click="closeWithdrawModal"
              >
                Selesai
              </button>
            </div>

            <form
              v-else
              class="withdraw-form"
              @submit.prevent="submitWithdrawal"
            >
              <div class="withdraw-balance-info">
                <span>Saldo tersedia</span>

                <strong>
                  {{ formatCurrency(data.balance.amount) }}
                </strong>
              </div>

              <div class="withdraw-field">
                <label for="withdraw-amount">
                  Nominal penarikan
                </label>

                <input
                  id="withdraw-amount"
                  v-model="withdrawAmount"
                  type="number"
                  min="1"
                  :max="maxWithdrawAmount"
                  step="1"
                  placeholder="Masukkan nominal"
                  required
                />

                <small>
                  Maksimal {{ formatCurrency(maxWithdrawAmount) }}
                </small>
              </div>

              <div class="withdraw-field">
                <label for="withdraw-method">
                  Tujuan pencairan
                </label>

                <select
                  id="withdraw-method"
                  v-model="withdrawMethod"
                  required
                >
                  <option value="Bank">Rekening Bank</option>
                  <option value="E-Wallet">E-Wallet</option>
                </select>
              </div>

              <div class="withdraw-field">
                <label for="destination-name">
                  Nama penerima
                </label>

                <input
                  id="destination-name"
                  v-model="destinationName"
                  type="text"
                  maxlength="100"
                  placeholder="Masukkan nama penerima"
                  required
                />
              </div>

              <div class="withdraw-field">
                <label for="destination-number">
                  {{ withdrawMethod === 'Bank' ? 'Nomor rekening' : 'Nomor e-wallet' }}
                </label>

                <input
                  id="destination-number"
                  v-model="destinationNumber"
                  type="text"
                  maxlength="30"
                  :placeholder="
                    withdrawMethod === 'Bank'
                      ? 'Masukkan nomor rekening'
                      : 'Masukkan nomor e-wallet'
                  "
                  required
                />
              </div>

              <div class="withdraw-summary">
                <div>
                  <span>Nominal penarikan</span>

                  <strong>
                    {{ formatCurrency(Number(withdrawAmount || 0)) }}
                  </strong>
                </div>

                <div>
                  <span>Biaya penarikan</span>

                  <strong>
                    {{ formatCurrency(withdrawFee) }}
                  </strong>
                </div>

                <div class="withdraw-total">
                  <span>Total saldo digunakan</span>

                  <strong>
                    {{ formatCurrency(totalWithdrawal) }}
                  </strong>
                </div>
              </div>

              <p
                v-if="withdrawError"
                class="withdraw-error"
                role="alert"
              >
                {{ withdrawError }}
              </p>

              <div class="withdraw-form-actions">
                <button
                  class="withdraw-cancel"
                  type="button"
                  @click="closeWithdrawModal"
                >
                  Batal
                </button>

                <button
                  class="withdraw-submit"
                  type="submit"
                >
                  Ajukan Penarikan
                </button>
              </div>

              <p class="withdraw-simulation-note">
                Pastikan nominal dan informasi tujuan pencairan sudah benar.
              </p>
            </form>
          </section>
        </div>
      </Teleport>
    </div>
  </DataState>
</template>
