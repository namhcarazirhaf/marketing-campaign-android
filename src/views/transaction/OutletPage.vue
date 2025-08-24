<template>
    <ion-page>
        <ion-content :fullscreen="true">
            <div id="selfie-container">
                <div class="tx-left">
                    <ion-icon :icon="arrowBackCircle" @click="back" />
                </div>
            </div>
            <div id="dashboard-container">
                <div style="text-align: center; font-size: 24px; font-weight: bold;">
                    New Outlet Order
                </div>
                <div class="form">
                    <label>Nama Outlet</label>
                    <IonInput v-model="outlet_code" hidden />
                    <IonInput v-model="outlet_name" full placeholder="Masukkan nama outlet"
                        style="text-transform: uppercase;" />
                </div>
                <div class="form">
                    <label>Alamat Outlet</label>
                    <IonInput v-model="outlet_address" full placeholder="Masukkan alamat"
                        style="text-transform: uppercase;" />
                </div>
                <div class="form">
                    <label>Outlet Owner</label>
                    <IonInput v-model="outlet_owner" full placeholder="Masukkan nama outlet"
                        style="text-transform: uppercase;" />
                </div>
                <div class="form">
                    <label>Outlet Phone</label>
                    <IonInput v-model="outlet_phone" full placeholder="Masukkan nomor telepon"
                        style="text-transform: uppercase;" />
                </div>
                <div class="tx-center">
                    <IonButton @click="outlet">Submit</IonButton>
                </div>
            </div>
        </ion-content>
    </ion-page>
</template>


<script>
// import systems
import { IonContent, IonPage, toastController, loadingController, IonIcon, IonModal } from '@ionic/vue';
import { Camera, CameraResultType } from '@capacitor/camera';
// import { Geolocation } from '@capacitor/geolocation';
import axios from 'axios';
import { arrowBackCircle, closeSharp } from 'ionicons/icons'


// import components
import IonSelect from "@/components/form/FormSelect.vue";
import IonInput from "@/components/form/FormInput.vue";
import IonButton from "@/components/form/FormButton.vue";

const dt = new Date();
const date = dt.getFullYear() + "-" + (dt.getMonth() + 1) + "-" + dt.getDate();
const time = dt.getHours().toString() + dt.getMinutes().toString();

export default {
    props: [],
    components: {
        IonContent, IonPage, IonButton, IonIcon, IonInput,
        //  IonModal,IonSelect
    },
    data() {
        return {
            showOutletModal: false,
            visitId: null,
            outlet_code: null,
            outlet_name: null,
            outlet_address: null,
            outlet_phone: null,
            outlet_owner: null,
            statusOptions: [
                { value: 0, text: 'Nonaktif' },
                { value: 1, text: 'Aktif' },
            ],
            outletOptions: [],
            submitTime: '',
        };
    },

    async mounted() {
        this.getOutlet();
    },
    setup() {
        return { arrowBackCircle };
    },
    methods: {
        routeTo: async function (e, url) {
            this.$router.push(url);
        },
        async outlet() {
            const loading = await loadingController.create({
                spinner: 'circles',
                message: 'Please wait...'
            });
            await loading.present();

            try {
                // 1. Pastikan users_id ada
                const userId = localStorage.getItem('id');
                if (!userId) {
                    throw new Error("User ID tidak ditemukan, silakan login ulang.");
                }
                console.log("Users ID:", userId);

                // 2. Ambil kode outlet dari backend
                const getCodeUrl = `${process.env.VUE_APP_API_URL}/mst/masterOutlet/getCode`;
                const response = await axios.get(getCodeUrl);
                // Periksa apakah response.data mengandung outlet_code (jika berbentuk objek)
                if (response.data && response.data.outlet_code) {
                    this.outlet_code = response.data.outlet_code.trim();
                } else if (typeof response.data === 'string') {
                    this.outlet_code = response.data.trim();
                } else {
                    throw new Error("Kode outlet tidak ditemukan!");
                }
                console.log("Kode outlet yang didapat:", this.outlet_code);

                // 3. Buat payload data untuk dikirim ke backend
                const post = {
                    users_id: userId,
                    outlet_name: this.outlet_name,
                    outlet_address: this.outlet_address,
                    outlet_phone: this.outlet_phone,
                    outlet_owner: this.outlet_owner,
                    outlet_code: this.outlet_code,
                    status: 1,
                    created_by: userId
                };
                console.log("Payload yang dikirim:", post);

                // 4. Kirim data ke backend melalui POST
                const addOutletUrl = `${process.env.VUE_APP_API_URL}/mst/masterOutlet/add`;
                const result = await axios.post(addOutletUrl, post);

                if (result.data.status) {
                    const toast = await toastController.create({
                        message: 'Anda berhasil menambahkan Outlet',
                        duration: 3000,
                        position: 'top'
                    });
                    await toast.present();
                    loading.dismiss();

                    // Redirect ke halaman visit setelah 100ms
                    setTimeout(() => {
                        window.location.replace('/visit');
                    }, 100);
                } else {
                    throw new Error(result.data.message || "Gagal menambahkan outlet");
                }
            } catch (e) {
                loading.dismiss();
                const errMessage = e.response?.data?.message || e.message || 'Terjadi kesalahan';
                console.error("Error saat menambahkan outlet:", errMessage);

                const toast = await toastController.create({
                    message: errMessage,
                    duration: 3000,
                    position: 'top'
                });
                await toast.present();
            }
        },

        back: function () {
            this.$router.back();
        },

        getOutlet: function () {
            return axios.get(process.env.VUE_APP_API_URL + 'mst/masterOutlet/show')
                .then(async (r) => {
                    // console.log(r)
                    const data = r.data.data;

                    data.forEach(item => {
                        this.outletOptions.push(
                            {
                                id: item.outlet_code,
                                text: item.outlet_name.toUpperCase()
                            }
                        )
                    });

                }).catch(async (e) => {
                    const err = e.response.data;
                    const toast = await toastController.create({
                        message: err.message,
                        duration: 3000,
                        position: 'top'
                    });
                    await toast.present();
                });
        }
    }
}
</script>


<style scoped>
#selfie-container {
    position: absolute;
    height: calc(240px + 2em);
    top: 0;
    left: 0;
    right: 0;
    overflow: hidden;
    z-index: -1;
    text-align: center;
}

#selfie-container ion-icon {
    margin: 10px 10px;
    font-size: 3em;
    color: grey;
    transition: .2s ease-in;
}

#selfie-container ion-icon:hover {
    color: black;
}

#selfie-container .image-selfie {
    width: 60%;
    height: auto;
}

.foto-selfie {
    margin-bottom: 3em !important;
    overflow: hidden;
    text-align: center;
}

.foto-selfie img {
    width: 80%;
    border-radius: 1em;
}

#dashboard-container {
    background: white;
    height: calc(100% + 2em);
    margin-top: 100px;
    border-radius: 2em 2em 0 0;
    padding: 3em 1em 1em 1em;
    box-shadow: 0 -0.2em 1em grey;
    color: black;
    overflow: auto;
}

#dashboard-container .form {
    margin: 50px 0;
    position: relative;
}

#dashboard-container .form>label {
    position: absolute;
    font-size: 12px;
    color: var(--ion-color-step-300);
    background: white;
    top: -9px;
    left: 24px;
    padding: 0 1em;
    z-index: 10;
}

#dashboard-container>* {
    margin: 1em 0;
}

#dashboard-container .btn-selfie {
    width: 100px;
    height: 100px;
    margin: 0 auto;
    position: relative;
    text-align: center;
    cursor: pointer;
}

#dashboard-container .btn-selfie label {
    position: absolute;
    top: -30px;
    left: -50px;
    right: -50px;
    width: 200px;
    font-size: 14px;
}

#dashboard-container .locate-container {
    padding-top: 3em;
    position: relative;
}

#dashboard-container .locate-container>label {
    font-size: 16px;
    position: absolute;
    top: 0;
    left: 0;
    border: 1px solid #cecece;
    border-radius: 1em;
    padding: 0.2em 0.5em;
}

#dashboard-container .locate-container .locate-content {
    margin-top: -1em;
    border: 1px solid #cecece;
    padding: 0.5em;
    border-radius: 0.5em;
}

.modal-form {
    display: flex;
    flex-direction: column;
    gap: 15px;
    padding: 20px;
}

.form-group {
    display: flex;
    flex-direction: column;
    gap: 5px;
}

label {
    font-size: 14px;
    font-weight: 600;
    color: #333;
}

.custom-input {
    border: 1px solid #ddd;
    border-radius: 8px;
    padding: 10px;
    font-size: 14px;
    background: #f9f9f9;
}

.button-group {
    margin-top: 20px;
}

.save-button {
    background-color: #3880ff;
    color: white;
    font-weight: bold;
    border-radius: 8px;
}
</style>
