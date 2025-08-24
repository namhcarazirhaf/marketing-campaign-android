<template>
  <ion-page>
    <ion-content :fullscreen="true">
      <div class="container">
        <div class="header">
          <img src="@/assets/img/kbp_logo.png" alt="kbp_logo">
        </div>
        <ion-card class="meeting-card">
          <ion-card-header>
            <ion-card-title>Hi, {{ name }}</ion-card-title>
            <ion-card-subtitle>
              <div class="jumbotron">
                <ion-icon :icon="calendar"></ion-icon>
                <span>{{ today }}</span>
              </div>
            </ion-card-subtitle>
          </ion-card-header>
          <ion-card-content v-if="mm_date" class="meeting-status">
            <div class="meeting-header">
              <img src="@/assets/icons/check.png" alt="Check Icon" class="icon" style="width: 15px; height: 15px;" />
              Absen Morning Meeting
            </div>
            <!-- Container baru untuk time dan status agar sejajar -->
            <div class="meeting-info">
              <div class="meeting-time">
                <img src="@/assets/icons/time.png" alt="Clock Icon" class="icon" style="width: 15px; height: 15px;" />
                <strong>{{ mm_time_in || "Waktu tidak tersedia" }}</strong>
              </div>
              <div class="meeting-status">
                <img src="@/assets/icons/pin.png" alt="Pin Icon" class="icon" style="width: 15px; height: 15px;" />
                <strong>{{ status_kehadiran || "Tidak diketahui" }}</strong>
              </div>
            </div>
          </ion-card-content>
          <!-- Jika user belum absen -->
          <ion-card-content v-else class="meeting-status warning">
            <!-- <img src="@/assets/icons/warning.png" alt="Check Icon" class="icon" style="width: 24px; height: 24px;" /> -->
            ⚠️ Anda belum Absen Morning Meeting
          </ion-card-content>
        </ion-card>
      </div>
      <div class="main-menu">
        <ion-grid>
          <ion-row>
            <ion-col class="row-menu">
              <div class="icon-menu ion-activatable ripple-parent circle"
                :style="{ 'pointer-events': (mm_time_out != null ? '' : (mm_time_in == null ? '' : 'none')), 'background-color': (mm_time_out != null ? '' : (mm_time_in == null ? '' : '#9ca79b')) }">
                <ion-ripple-effect></ion-ripple-effect>
                <!-- <ion-icon aria-hidden="true" :icon="logIn" @click="() => router.push('/visit/morningMeeting')" /> -->
                <img src="@/assets/icons/meeting.png" alt="Meeting Icon" class="icon"
                  @click="checkBeforeNavigate('/visit/morningMeeting')" :disabled="isLoading" />

                <!-- <ion-icon aria-hidden="true" :icon="logIn" @click="checkBeforeNavigate('/visit/morningMeeting')" /> -->
              </div>
              <br>
              <label>Morning Meeting</label>
            </ion-col>
            <ion-col class="row-menu">
              <div class="icon-menu ion-activatable ripple-parent circle">
                <ion-ripple-effect></ion-ripple-effect>
                <!-- <ion-icon aria-hidden="true" :icon="locationSharp" @click="() => router.push('/visit/checkIn')" /> -->
                <img src="@/assets/icons/visit.png" alt="Check Icon" class="icon"
                  @click="checkBeforeNavigate('/visit/checkIn')" :disabled="isLoading" />

                <!-- <ion-icon aria-hidden="true" :icon="logIn" @click="() => router.push('/visit/checkIn')" /> -->
              </div>
              <br>
              <label>Visit</label>
            </ion-col>
            <ion-col class="row-menu">
              <div class="icon-menu ion-activatable ripple-parent circle">
                <ion-ripple-effect></ion-ripple-effect>
                <!-- <ion-icon aria-hidden="true" :icon="storefrontSharp" @click="() => router.push('/outlet')" /> -->
                <img src="@/assets/icons/clinic.png" alt="Clinic Icon" class="icon"
                  @click="() => router.push('/outlet')" />
              </div>
              <br>
              <label>New Outlet Order</label>
            </ion-col>
            <ion-col class="row-menu">
              <div class="icon-menu ion-activatable ripple-parent circle">
                <ion-ripple-effect></ion-ripple-effect>
                <!-- <ion-icon aria-hidden="true" :icon="document" @click="() => router.push('/visit/visitRekap')" /> -->
                <img src="@/assets/icons/report.png" alt="Report Icon" class="icon"
                  @click="() => router.push('/visit/visitRekap')" />
              </div>
              <br>
              <label>Rekap</label>
            </ion-col>
          </ion-row>
        </ion-grid>
      </div>

      <ion-refresher slot="fixed" @ionRefresh="handleRefresh($event)">
        <ion-refresher-content></ion-refresher-content>
      </ion-refresher>
    </ion-content>
  </ion-page>
</template>

<script>
import {
  IonPage,
  IonContent,
  IonCol,
  IonGrid,
  IonRow,
  IonIcon,
  IonRippleEffect,
  IonCard,
  IonCardContent,
  IonCardHeader,
  IonCardSubtitle,
  IonCardTitle,
  useIonRouter,
  useBackButton,
  toastController,
  IonRefresher,
  IonRefresherContent,
  loadingController,
  alertController,
} from '@ionic/vue';

import { mail, logIn, addCircleSharp, locationSharp, storefrontSharp, time, mailOpen, location, document, personCircle, calendar, checkmarkCircleOutline, timeOutline, closeCircleOutline } from 'ionicons/icons';
import { useRouter } from 'vue-router';
import { Geolocation } from '@capacitor/geolocation';
import { App } from '@capacitor/app';
// import { Device } from '@capacitor/device';
import axios from 'axios';

export default {
  components: {
    IonPage,
    IonContent,
    IonCol,
    IonGrid,
    IonRow,
    IonIcon,
    IonRippleEffect,
    IonCard,
    IonCardContent,
    IonCardHeader,
    IonCardSubtitle,
    IonCardTitle,
    IonRefresher,
    IonRefresherContent
  },
  setup() {

    // gps setup
    const printCurrentPosition = async () => {
      const coordinates = await Geolocation.getCurrentPosition({ enableHighAccuracy: true, timeout: 1000 });
      return coordinates;
    };

    // location setup
    (async () => {
      Geolocation.checkPermissions().then(async (r) => {
        // console.log(r)
        // const toast = await toastController.create({
        //   message: r.location,
        //   duration: 3000,
        //   position: 'bottom'
        // });
        // await toast.present();
        if (r.location == 'denied') {
          Geolocation.requestPermissions();
        }
      }).catch(async () => {
        const toast = await toastController.create({
          message: 'Hidupkan Location Perangkat Anda.',
          duration: 3000,
          position: 'bottom'
        });
        await toast.present();
      });
    })();

    const ionRouter = useIonRouter();
    useBackButton(-1, () => {
      if (!ionRouter.canGoBack()) {
        App.exitApp();
      }
    });

    const handleRefresh = () => {
      window.location.reload();
      setTimeout(() => {
        event.target.complete();
      }, 1000);
    };

    const router = useRouter();
    return { handleRefresh, useBackButton, router, time, printCurrentPosition, addCircleSharp, locationSharp, logIn, mail, mailOpen, storefrontSharp, location, document, personCircle, calendar, checkmarkCircleOutline, closeCircleOutline, timeOutline };
  },
  data() {
    const days = ['Minggu', 'Senin', 'Selasa', 'Rabu', 'Kamis', 'Jumat', 'Sabtu'];
    const d = new Date()
    const day_name = days[d.getDay()] + ', ' + d.getDate() + '-' + ('0' + (d.getMonth() + 1)).slice(-2) + '-' + d.getFullYear();
    return {
      today: day_name,
      morning_meeting: null,
      mm_time_in: null,
      mm_time_out: null,
      mm_date: null,
      mm_latitude_in: null,
      mm_longitude_in: null,
      profile_name: null,
      status_kehadiran: null,
      isLoading: false, // Prevent double-click
      attendee_time_in: null,
      attendee_time_out: null,
      visit_time_in: null,
      visit_time_out: null,
      name: null,
    };
  },
  async mounted() {
    this.checkSession();
    this.getData();
    this.getUserAttendance();
    // this.menu = this.tmp_menu;
  },
  methods: {
    async checkSession() {
      // check token akses
      axios.get(process.env.VUE_APP_API_URL + 'mst/user/getByUserId/' + localStorage.getItem('id'),
        {
          dataType: "json",
          headers: {
            Authorization: 'bearer ' + localStorage.getItem('token')
          }
        }).then((response) => {
          const data = response.data.data;
          this.name = data.profile_name; // Nama depan sudah benar sekarang
        }).catch(async (e) => {
          const err = e.response.data;
          const toast = await toastController.create({
            message: 'Sesi anda telah berakhir',
            duration: 3000,
            position: 'top'
          });

          await toast.present();
          if (err.code == 401) {
            localStorage.clear()
            this.$router.replace('/login', 'forward');
          }
        });
    },
    // pengecekan user untuk disable absen in atau out
    async getData() {
      const loading = await loadingController.create({
        message: "Mohon tunggu...",
        spinner: "circles",
      });
      await loading.present();

      try {
        const userId = localStorage.getItem("id");
        if (!userId) {
          // console.warn("User ID tidak ditemukan di localStorage");
          return;
        }

        const apiUrl = `${process.env.VUE_APP_API_URL}trx/meeting/getByUserId/${userId}`;

        const response = await axios.get(apiUrl);

        if (!response.data || !response.data.data || response.data.data.length === 0) {
          this.status_kehadiran = "Belum Absen";
          // console.warn("Anda belum melakukan morning meeting hari ini.");
          return;
        }

        const morning_meeting = response.data.data[0];

        // Cek apakah ada data profile_name
        if (!morning_meeting.profile_name) {
          // console.warn("Nama tidak tersedia di API.");
          return;
        }

        // Ambil tanggal hari ini dalam format YYYY-MM-DD
        const today = new Date().toISOString().split("T")[0];

        // Bandingkan dengan tanggal meeting
        if (!morning_meeting.mm_date || morning_meeting.mm_date !== today) {
          this.status_kehadiran = "Belum Absen";
          // console.warn("Anda belum melakukan morning meeting hari ini");
          return;
        }

        // Jika sudah absen, simpan datanya
        this.mm_date = morning_meeting.mm_date;
        this.mm_time_in = morning_meeting.mm_time_in || "Tidak tersedia";
        this.status_kehadiran = morning_meeting.status_kehadiran || "Hadir";

        // Set nama depan saja
        this.name = morning_meeting.profile_name.split(" ")[0] || "User";

      } finally {
        loading.dismiss();
      }
    },
    async getUserAttendance() {
      try {
        const userId = localStorage.getItem("id");
        if (!userId) throw new Error("User ID tidak ditemukan.");

        const response = await axios.get(`${process.env.VUE_APP_API_URL}trx/attendee/getByUsersId/${userId}`);
        const data = response.data.data[0];

        if (data) {
          this.attendee_time_in = data.attendee_time_in;
          this.attendee_time_out = data.attendee_time_out;
          this.visit_time_in = data.attendee_time_in;
          this.visit_time_out = data.attendee_time_out;
        }
      } catch (e) {
        // console.error("Error mengambil data absen:", e);
      }
    },

    async checkBeforeNavigate(menu) {
      if (this.isLoading) return;
      this.isLoading = true;

      try {
        const userId = localStorage.getItem("id");
        if (!userId) throw new Error("User ID tidak ditemukan.");

        // Ambil data absen tanpa menampilkan loading terlebih dahulu
        const response = await axios.get(`${process.env.VUE_APP_API_URL}trx/attendee/getByUsersId/${userId}`);
        const data = response.data.data[0];

        if (!data || !data.attendee_time_in) {
          // Jika tidak ada data absen, baru tampilkan loading dan arahkan ke /absensi
          const loading = await loadingController.create({
            message: "Memeriksa absen...",
            spinner: "circles",
          });
          await loading.present();

          this.router.push("/absensi");
          await loading.dismiss();
        } else {
          // Jika sudah ada data absen, langsung navigasi tanpa loading
          this.router.push(menu);
        }
      } catch (e) {
        const toast = await toastController.create({
          message: "Terjadi kesalahan saat mengecek absen.",
          duration: 3000,
          position: "top"
        });
        await toast.present();
      } finally {
        this.isLoading = false;
      }
    },

  },
}
</script>

<style scoped>
.container {
  position: absolute;
  width: 100%;
  height: 13em;
  background-color: #B4CFB0;
  border-radius: 0 0 1em 1em;
}

.container .header {
  position: absolute;
  left: 0;
  top: 0;
  right: 0;
  margin: 2em auto;
  text-align: center;
}

.container ion-card {
  position: absolute;
  border: solid 1.5px rgb(133, 133, 133);
  box-shadow: 0px 3px 10px #303030;
  width: 90%;
  margin: 11em auto;
  /* height: 7em; */
  border-radius: 1em;
  top: 0;
  left: 0;
  right: 0;
  background: #FFFFFF;
}

.container ion-card-title {
  color: #000000;
  font-size: 1.2em;
  text-transform: uppercase;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
  max-width: 300px;
}

.container .jumbotron {
  font-size: 1em;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
  max-width: 400px;
}

.jumbotron span {
  font-size: 1.3em;
}

.container .jumbotron ion-icon {
  float: left;
  font-size: 1.5em;
  color: #E97777;
  margin-right: 5px;
}

.container ion-card-content {
  margin-top: -.5em;
  margin-bottom: -.5em;
  float: right;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
  max-width: 400px;
}

ion-ripple-effect {
  border-radius: 1em;
}

.main-menu {
  margin: 18em auto;
  width: 100%;
  position: absolute;
}

.main-menu ion-col {
  text-align: center;
}

ion-col .icon-menu {
  box-shadow: 2px 2px 3px #303030;
  margin: 5px 0px;
  padding: 5px 10px;
  background-color: #B4CFB0;
  border-radius: 1em;
  /* height: 5em; */
  border: solid 1px #0A6EBD;
  /* margin: 1em 1em; */
  text-align: center;
  display: inline-block;
}

ion-col label {
  font-size: 14px;
  color: #000000;
}

.main-menu ion-icon {
  display: inline-block;
  font-size: 40px;
  color: #ffffff;
  margin-top: 10px;
}

.ripple-parent {
  position: relative;
  overflow: hidden;
  border: 1px solid #ddd;
}

.circle {
  border-radius: 50%;
}

.meeting-info {
  display: flex;
  justify-content: space-between;
  /* Menjaga jarak antara elemen */
  align-items: center;
  /* Agar sejajar secara vertikal */
  gap: 5px;
  /* Beri jarak antara elemen */
}

.meeting-time,
.meeting-status {
  display: flex;
  align-items: center;
  /* Sejajarkan ikon dengan teks */
  gap: 1px;
  /* Beri jarak kecil antara ikon dan teks */
}

.success-icon {
  color: green;
  font-size: 20px;
}

ion-card-content {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  /* Pastikan teks rata kiri */
}
</style>