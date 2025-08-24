<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Campaign</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content>
      <div class="paper">
        <div class="container">
          <!-- Selector Tahun & Bulan -->
          <div class="periode-selector">
            <ion-item>
              <ion-label position="stacked">Pilih Tahun</ion-label>
              <ion-select v-model="selectedYear" interface="popover" @ionChange="onChangePeriode">
                <ion-select-option v-for="year in years" :key="year" :value="year">
                  {{ year }}
                </ion-select-option>
              </ion-select>
            </ion-item>

            <ion-item>
              <ion-label position="stacked">Pilih Bulan</ion-label>
              <ion-select v-model="selectedMonth" interface="popover" @ionChange="onChangePeriode">
                <ion-select-option v-for="bulan in months" :key="bulan.value" :value="bulan.value">
                  {{ bulan.label }}
                </ion-select-option>
              </ion-select>
            </ion-item>
          </div>
        </div>
      </div>

      <!-- Campaign Cards -->
      <ion-card v-for="item in items" :key="item.broadcast_code" @click="openDetail(item); readStatus(item)"
        class="campaign-card">
        <ion-card-header>
          <img :src="item.campaign_img" class="campaign-image" />
          <ion-card-title>{{ item.cabang_name }} - {{ item.channel_name }}</ion-card-title>
          <ion-card-title>{{ item.campaign_name }}</ion-card-title>

          <!-- Chips -->
          <ion-chip :color="(item.periode_status || '').toLowerCase().trim() === 'akan datang' ? 'secondary' :
            (item.periode_status || '').toLowerCase().trim() === 'sedang berjalan' ? 'primary' :
              (item.periode_status || '').toLowerCase().trim() === 'tidak berlaku' ? 'success' :
                'medium'">
            {{ item.periode_status }}
          </ion-chip>
          <ion-chip color="warning">
            {{ item.periode }}
          </ion-chip>

          <!-- Eye Icon -->
          <ion-icon :icon="eyeOutline" :color="item.sales_response === 1 ? 'success' : 'medium'" />

        </ion-card-header>
      </ion-card>

      <!-- Modal Detail -->
      <ion-modal :is-open="showModal" @didDismiss="showModal = false">
        <ion-header>
          <ion-toolbar>
            <ion-title>Detail Campaign</ion-title>
            <ion-buttons slot="end">
              <ion-button @click="close()">Close</ion-button>
            </ion-buttons>
          </ion-toolbar>
        </ion-header>
        <ion-content class="ion-padding">
          <img :src="selectedItem?.campaign_img"
            style="width: 100%; height: 200px; object-fit: cover; border-radius: 10px; margin-bottom: 1rem;" />

          <h2>{{ selectedItem?.campaign_name }}</h2>
          <p><strong>Jenis:</strong> {{ selectedItem?.campaign_tipe }}</p>
          <p><strong>Periode:</strong> {{ formatPeriode(selectedItem?.start_periode, selectedItem?.end_periode) }}</p>
          <p><strong>Deskripsi:</strong> {{ selectedItem?.campaign_description }}</p>
          <p><strong>Brand:</strong> {{ selectedItem?.campaign_brand }}</p>
          <p><strong>Store:</strong> {{ selectedItem?.campaign_store }}</p>
          <p><strong>Cabang:</strong> {{ selectedItem?.cabang_name }}</p>

          <ion-chip v-if="selectedItem.periode_status === 'sedang berjalan'" color="primary">
            {{ selectedItem.periode_status }}
          </ion-chip>
          <ion-chip v-else color="secondary">
            {{ selectedItem.periode_status }}
          </ion-chip>

          <ion-chip>
            <ion-icon slot="start" icon="eye-outline"
              :color="selectedItem?.sales_response === 1 ? 'success' : 'medium'" />
            {{ selectedItem?.sales_response === 1 ? 'Sudah Dibaca' : 'Belum Dibaca' }}
          </ion-chip>
        </ion-content>
      </ion-modal>
    </ion-content>
  </ion-page>
</template>

<script>
import {
  IonPage, IonContent, IonHeader, IonToolbar, IonTitle,
  IonItem, IonLabel, IonSelect, IonSelectOption,
  IonCard, IonCardHeader, IonCardTitle,
  IonChip, IonModal, IonButtons, IonButton,
  IonIcon
} from '@ionic/vue'

import axios from 'axios'
import { eyeOutline } from 'ionicons/icons'

export default {
  components: {
    IonPage, IonContent, IonHeader, IonToolbar, IonTitle,
    IonItem, IonLabel, IonSelect, IonSelectOption,
    IonCard, IonCardHeader, IonCardTitle,
    IonChip, IonModal, IonButtons, IonButton,
    IonIcon
  },
  data() {
    const currentYear = new Date().getFullYear()
    return {
      eyeOutline,
      items: [],
      selectedItem: null,
      showModal: false,
      selectedYear: currentYear,
      selectedMonth: ('0' + (new Date().getMonth() + 1)).slice(-2),
      years: [currentYear, currentYear - 1, currentYear - 2],
      months: [
        { label: 'Januari', value: '01' }, { label: 'Februari', value: '02' },
        { label: 'Maret', value: '03' }, { label: 'April', value: '04' },
        { label: 'Mei', value: '05' }, { label: 'Juni', value: '06' },
        { label: 'Juli', value: '07' }, { label: 'Agustus', value: '08' },
        { label: 'September', value: '09' }, { label: 'Oktober', value: '10' },
        { label: 'November', value: '11' }, { label: 'Desember', value: '12' }
      ]
    }
  },
  mounted() {
    this.getPayrollData()
  },
  methods: {
    async getPayrollData() {
      const periode = `${this.selectedYear}-${this.selectedMonth}`
      const payload = {
        users_id: localStorage.getItem('id'),
        periode: periode
      }

      try {
        const response = await axios.post(
          process.env.VUE_APP_API_URL + 'mst/masterCampaign/getCampaignByAss',
          payload,
          {
            headers: {
              Authorization: 'bearer ' + localStorage.getItem('token'),
            },
          }
        )

        this.items = Array.isArray(response.data.data) ? response.data.data : []
        console.log(this.items);
      } catch (error) {
        console.error('Gagal mengambil data:', error)
      }
    },
    onChangePeriode() {
      this.items = []
      this.getPayrollData()
    },
    openDetail(item) {
      this.selectedItem = item
      this.showModal = true
    },
    async readStatus(item) {
      this.response = item.sales_response;
      this.status = item.baca_status;
      this.manager = item.manager;
      if (this.response == 1 || this.status == 0 || this.manager == 1) {
        return false;
      }
      const dibaca = {
        broadcast_code: item.broadcast_code,
        response: this.response,
        updated_by: localStorage.getItem('id')
      };
      console.log(dibaca);
      try {
        const response = await axios.post(
          process.env.VUE_APP_API_URL + 'mst/masterCampaign/salesReadCampaign',
          dibaca,
          {
            headers: {
              Authorization: 'bearer ' + localStorage.getItem('token'),
            },
          }
        )

        this.items = Array.isArray(response.data.data) ? response.data.data : []
        console.log(this.items);
      } catch (error) {
        console.error('Gagal mengambil data:', error)
      }
    },
    formatPeriode(start, end) {
      const startDate = new Date(start).toISOString().split('T')[0]
      const endDate = new Date(end).toISOString().split('T')[0]
      return `${startDate} s/d ${endDate}`
    },
    close() {
      this.showModal = false;
      this.items = [];
      this.getPayrollData();
    }
  }
}
</script>

<style scoped>
.paper {
  background-color: white;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
  margin: 20px;
  border-radius: 10px;
}

.container {
  padding: 20px;
}

.periode-selector ion-item {
  margin-bottom: 10px;
}

.campaign-card {
  text-align: center;
}

.campaign-image {
  width: 100%;
  height: 200px;
  object-fit: contain;
  margin-bottom: 10px;
}
</style>
