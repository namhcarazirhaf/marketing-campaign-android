<template>
    <ion-page>
        <ion-content :fullscreen="true">
            <div id="bg-container">
                <div class="tx-left">
                    <ion-icon :icon="arrowBackCircle" @click="back" />
                </div>
            </div>

            <div id="dashboard-container">
                <div class="header">
                    <h2>Rekap Visit</h2>
                </div>

                <div class="form mulai">
                    <label>Mulai</label>
                    <IonInput type="date" :min="minDate" v-model="mulai" full />
                </div>
                <div class="form sampai">
                    <label>Sampai</label>
                    <IonInput type="date" v-model="sampai" full />
                </div>
                <div class="tx-center">
                    <IonButton type="button" @click="getData">Lihat</IonButton>
                </div>

                <ion-card v-for="item in data" :key="item.id" style="border: 2px solid #87CEFA;">
                    <ion-item>
                        <ion-thumbnail slot="start">
                            <img :src="item.images_visit_in" alt="Visit Image" />
                        </ion-thumbnail>
                        <ion-label>
                            <h3 v-if="item.outlet_name" class="outlet-name">
                                {{ item.outlet_name }}
                            </h3>
                            <p>Activity: {{ item.activity.toUpperCase() }}</p>
                            <p>Keterangan: {{ item.keterangan.toUpperCase() }}</p>
                            <p>PIC Outlet: {{ item.pic_outlet.toUpperCase() }}</p>
                            <p>
                                <ion-icon :icon="calendarSharp" style="color: red;"></ion-icon>
                                {{ item.visit_date.toUpperCase() }}

                                <ion-icon :icon="alarmSharp" style="color: green;"></ion-icon>
                                {{ item.visit_time_in.toUpperCase() }}
                            </p>

                        </ion-label>
                    </ion-item>
                </ion-card>
            </div>
        </ion-content>
    </ion-page>
</template>

<script>
import {
    IonContent, IonPage, toastController, loadingController, IonIcon, IonCard, IonThumbnail
} from '@ionic/vue';
import axios from 'axios';
import { alarmSharp, arrowBackCircle, calendarSharp } from 'ionicons/icons';
import { defineComponent } from 'vue';

// Import Komponen Form
import IonButton from "@/components/form/FormButton.vue";
import IonInput from "@/components/form/FormInput.vue";

export default defineComponent({
    components: {
        IonContent, IonPage, IonButton, IonInput, IonIcon,
        IonCard, IonThumbnail
    },
    data() {
        return {
            data: [],
            minDate: null,
            mulai: null,
            sampai: null
        };
    },
    setup() {
        return { arrowBackCircle, calendarSharp, alarmSharp };
    },
    mounted() {
        this.setDefaultDates();
        this.getRekapByCustomer();

    },
    methods: {
        getRekapByCustomer() {
            return axios
                .get(process.env.VUE_APP_API_URL + "trx/visit/getByCustomerCode/" + localStorage.getItem('customer_code'), {
                    dataType: "json",
                })
                .then((response) => {
                    const data = response.data.data;
                    if (data && data.customer_code) {
                        this.customerCode = data.customer_code;
                    } else {
                        this.customerCode = "Tidak ditemukan";
                    }
                })
                .catch(async (e) => {
                    const err = e.response?.data || { message: "Terjadi kesalahan" };
                    const toast = await toastController.create({
                        message: err.message,
                        duration: 3000,
                        position: 'top'
                    });
                    await toast.present();
                });
        },
        setDefaultDates() {
            const today = new Date();
            const firstDay = new Date(today.getFullYear(), today.getMonth(), 1);

            // Format YYYY-MM-DD agar tidak ada masalah dengan angka bulan
            const formatDate = (date) => date.toISOString().split('T')[0];

            this.mulai = formatDate(firstDay);
            this.sampai = formatDate(today);
            this.minDate = "2023-01-01"; // Atur batasan minimal tanggal jika diperlukan
        },
        async getData() {
            const loading = await loadingController.create({
                spinner: 'circles',
                message: 'Mohon tunggu...'
            });
            await loading.present();

            const post = {
                users_id: localStorage.getItem('id'),
                start: this.mulai,
                end: this.sampai
            };

            try {
                const response = await axios.post(
                    process.env.VUE_APP_API_URL + "trx/visit/getVisitByPeriode",
                    post
                );
                loading.dismiss();
                this.data = response.data.data || [];

                if (this.data.length === 0) {
                    const toast = await toastController.create({
                        message: 'Data Kosong',
                        duration: 3000,
                        position: 'top'
                    });
                    await toast.present();
                }
            } catch (e) {
                loading.dismiss();
                const err = e.response?.data || { message: "Terjadi kesalahan" };
                const toast = await toastController.create({
                    message: err.message,
                    duration: 3000,
                    position: 'top'
                });
                await toast.present();
            }
        },
        back() {
            this.$router.back();
        }
    }
});
</script>

<style scoped>
#bg-container {
    position: absolute;
    height: 240px;
    top: 0;
    left: 0;
    right: 0;
    overflow: hidden;
    z-index: -1;
    text-align: center;
}

#bg-container ion-icon {
    margin: 10px;
    font-size: 3em;
    color: grey;
    transition: .2s;
}

#bg-container ion-icon:hover {
    color: black;
}

#dashboard-container {
    background: white;
    height: 100%;
    margin-top: 100px;
    border-radius: 2em 2em 0 0;
    padding: 3em 1em;
    box-shadow: 0 -0.2em 1em grey;
    color: black;
    overflow: auto;
}

#dashboard-container .form {
    position: relative;
    margin-bottom: 1em;
}

#dashboard-container .form label {
    position: absolute;
    font-size: 14px;
    color: var(--ion-color-step-300);
    background: white;
    top: -9px;
    padding: 0 1em;
    z-index: 10;
}

.header h2 {
    text-align: center;
    margin-top: -2em;
    text-shadow: 0 0 3px #a3a3a3;
    margin-bottom: 1em;
}

ion-card {
    margin: 10px;
    border-radius: 10px;
    overflow: hidden;
}

ion-thumbnail img {
    width: 130px;
    height: 80px;
    object-fit: cover;
    border-radius: 8px;
}

ion-label p {
    margin: 2px 0;
    font-size: 14px;
    color: #333;
}

.outlet-name {
    font-weight: bold;
    color: #007bff;
    text-transform: uppercase;
}
</style>
