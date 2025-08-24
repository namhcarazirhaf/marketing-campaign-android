<template>
  <ion-page>
    <ion-tabs>
      <ion-router-outlet></ion-router-outlet>

      <ion-tab-bar slot="bottom">
        <ion-tab-button id="dashboard" tab="dashboard" href="/dashboard">
          <ion-icon aria-hidden="true" :icon="fingerPrintSharp" />
          <ion-label>Absensi</ion-label>
        </ion-tab-button>

        <ion-tab-button tab="eSlip" href="/eSlip">
          <div class="icon-wrapper">
            <ion-icon aria-hidden="true" :icon="megaphoneSharp" />
            <div v-if="jumlahBelumDibacaRef > 0" class="badge">
              {{ jumlahBelumDibacaRef }}
            </div>
          </div>
          <ion-label>Campaign</ion-label>
        </ion-tab-button>


        <!-- Menu Visit hanya tampil jika user memiliki akses -->
        <ion-tab-button v-if="showVisitTab" tab="visit" href="/visit" @click="getKFTD">
          <ion-icon aria-hidden="true" :icon="locationSharp" />
          <ion-label>Visit</ion-label>
        </ion-tab-button>

        <ion-tab-button tab="profile" href="/profile">
          <ion-icon aria-hidden="true" :icon="person" />
          <ion-label>Profile</ion-label>
        </ion-tab-button>
      </ion-tab-bar>
    </ion-tabs>
  </ion-page>
</template>

<script setup lang="ts">
/* eslint-disable */
import {
  IonTabBar,
  IonTabButton,
  IonTabs,
  IonIcon,
  IonPage,
  IonRouterOutlet,
} from '@ionic/vue';
import {
  person,
  fingerPrintSharp,
  megaphoneSharp,
  locationSharp,
} from 'ionicons/icons';
import { ref, onMounted } from 'vue';
import axios from 'axios';

// State
const items = ref<any[]>([]);
const showVisitTab = ref(false);

// Fetch user data (kalau diperlukan untuk kebutuhan lainnya)
const fetchUserData = async () => {
  try {
    const userId = localStorage.getItem('id');
    if (!userId) return;

    const response = await axios.get(
      `${process.env.VUE_APP_API_URL}mst/user/getByUserId/${userId}`,
      {
        headers: {
          Authorization: 'bearer ' + localStorage.getItem('token'),
        },
      }
    );

    console.log('User data:', response.data);
  } catch (error) {
    console.error('Error fetching user data:', error);
  }
};

// Cek apakah user punya data visit
const getKFTD = async () => {
  try {
    const userId = localStorage.getItem('id');
    if (!userId) return;

    const response = await axios.get(
      `${process.env.VUE_APP_API_URL}mst/user/getKFTDid/${userId}`,
      {
        headers: {
          Authorization: 'bearer ' + localStorage.getItem('token'),
        },
      }
    );

    showVisitTab.value = response.data?.status === true;
  } catch (error) {
    console.error('Error fetching KFTD data:', error);
  }
};

// Ambil data campaign
const jumlahBelumDibacaRef = ref(0);
const getPayrollData = async () => {
  const currentYear = new Date().getFullYear();
  const selectedYear = currentYear;
  const selectedMonth = ('0' + (new Date().getMonth() + 1)).slice(-2);
  const periode = `${selectedYear}-${selectedMonth}`;

  const payload = {
    users_id: localStorage.getItem('id'),
    periode: periode,
  };

  try {
    const response = await axios.post(
      `${process.env.VUE_APP_API_URL}mst/masterCampaign/getCampaignByAss`,
      payload,
      {
        headers: {
          Authorization: 'bearer ' + localStorage.getItem('token'),
        },
      }
    );

    jumlahBelumDibacaRef.value = response.data.response;
    console.log('Jumlah campaign belum dibaca:', jumlahBelumDibacaRef);

    // Jika ingin simpan ke variabel reactive:
    // jumlahBelumDibacaRef.value = jumlahBelumDibaca;

  } catch (error) {
    console.error('Gagal mengambil data campaign:', error);
  }
};


// onMounted
onMounted(() => {
  getKFTD();
  fetchUserData();
  getPayrollData();
});
</script>

<style scoped>
ion-tab-bar {
  --background: #e3f4f4;
}

ion-tab-button {
  --color-selected: #114167;
}

ion-icon {
  font-size: 25px;
}

.icon-wrapper {
  position: relative;
  display: inline-block;
}

.badge {
  position: absolute;
  top: -6px;
  right: -10px;
  background-color: red;
  color: white;
  border-radius: 50%;
  padding: 2px 6px;
  font-size: 10px;
  font-weight: bold;
  line-height: 1;
  min-width: 18px;
  text-align: center;
}

</style>
