<template>
    <ion-page>
        <ion-content :fullscreen="true">
            <div id="selfie-container">
                <div class="tx-left">
                    <ion-icon :icon="arrowBackCircle" @click="back" />
                </div>
            </div>
            <div id="dashboard-container">
                <div v-if="selfie" class="foto-selfie">
                    <img :src="selfie" alt="Foto Selfie" />
                </div>

                <div class="btn-selfie" @click.prevent="takePic" v-if="akses_kamera">
                    <label>Ambil gambar</label>
                    <img src="@/assets/img/cam.png" alt="Camera" />
                </div>
                <IonButtons slot="end">
                    <IonButton @click="showOutletModal = true">
                        <ion-icon :icon="storefrontSharp" style="font-size: 35px;"></ion-icon>
                    </IonButton>
                </IonButtons>
                <div class="form">
                    <label>Lokasi Kerja</label>
                    <IonInput v-model="placement_name" readonly style="text-transform: uppercase;" full />
                </div>
                <div class="form" ref="dropdown">
                    <label>Outlet Visit</label>
                    <!-- Input pencarian -->
                    <IonInput v-model="searchQuery" @focus="showDropdown = true" placeholder="Cari Outlet..."
                        @ionInput="filterOutlets" full />
                    <!-- Dropdown -->
                    <IonList v-if="showDropdown && filteredOutlets.length" class="dropdown-list">
                        <IonItem v-for="outlet in filteredOutlets" :key="outlet.id" @click="selectOutlet(outlet)"
                            class="dropdown-item">
                            {{ outlet.text }}
                        </IonItem>
                    </IonList>
                </div>
                <!-- <div class="form">
                    <label>Target Visit</label>
                    <IonSelect v-model="target_code" :options="targetOptions" full />
                </div> -->
                <div class="form">
                    <label>Activity</label>
                    <IonTextarea v-model="activity" full style="text-transform: uppercase;" />
                </div>
                <div class="form">
                    <label>Keterangan</label>
                    <IonTextarea v-model="keterangan" full style="text-transform: uppercase;" />
                </div>
                <div class="form">
                    <label>PIC Outlet</label>
                    <IonTextarea v-model="pic_outlet" full style="text-transform: uppercase;" />
                </div>
                <!-- <div class="form" v-if="firstVisitOfDay">
                    <label>Morning Meeting</label>
                    <IonTextarea v-model="status_kehadiran" full />
                </div> -->
                <div class="tx-center">
                    <IonButton v-if="selfie != null && outlet_code != null" @click="visit">Submit</IonButton>
                </div>
            </div>
        </ion-content>
        <ion-modal :is-open="showOutletModal" @didDismiss="closeModal">
            <ion-header>
                <ion-toolbar>
                    <ion-title>Tambah Outlet</ion-title>
                    <ion-buttons slot="end">
                        <ion-button @click="showOutletModal = false">Close</ion-button>
                    </ion-buttons>
                </ion-toolbar>
            </ion-header>
            <ion-content class="ion-padding">
                <div class="modal-form">
                    <div class="form-group">
                        <label for="newOutletName">Nama Outlet</label>
                        <IonInput v-model="newOutletCode" hidden />
                        <IonInput v-model="newOutletName" placeholder="Masukkan nama outlet" class="custom-input"
                            style="text-transform: uppercase;" />
                    </div>
                    <!-- 
                    <div class="form-group">
                        <label for="newOutletCode">Kode Outlet</label>
                        <IonInput v-model="newOutletCode" placeholder="Masukkan kode outlet" class="custom-input" />
                    </div> -->

                    <div class="form-group">
                        <label for="newOutletAddress">Alamat</label>
                        <IonInput v-model="newOutletAddress" placeholder="Masukkan alamat" class="custom-input"
                            style="text-transform: uppercase;" />
                    </div>

                    <div class="form-group">
                        <label for="newOutletOwner">Owner</label>
                        <IonInput v-model="newOutletOwner" placeholder="Masukkan nama outlet" class="custom-input"
                            style="text-transform: uppercase;" />
                    </div>
                    <div class="form-group">
                        <label for="newOutletPhone">Telepon</label>
                        <IonInput v-model="newOutletPhone" placeholder="Masukkan nomor telepon" class="custom-input"
                            type="tel" style="text-transform: uppercase;" />
                    </div>
                    <div class="button-group">
                        <IonButton expand="block" @click="addOutlet" class="save-button">
                            <IonIcon :icon="saveOutline" slot="start" />
                            Simpan
                        </IonButton>
                    </div>
                </div>
            </ion-content>
        </ion-modal>
    </ion-page>
</template>


<script>
// import systems
import { IonContent, IonPage, toastController, loadingController, IonIcon, IonModal } from '@ionic/vue';
import { Camera, CameraResultType, CameraSource } from '@capacitor/camera';
// import { Geolocation } from '@capacitor/geolocation';
import axios from 'axios';
import { arrowBackCircle, storefrontSharp, closeSharp } from 'ionicons/icons'


// import components
import IonTextarea from "@/components/form/FormTextarea.vue";
import IonSelect from "@/components/form/FormSelect.vue";
import IonInput from "@/components/form/FormInput.vue";
import IonButton from "@/components/form/FormButton.vue";

const dt = new Date();
const date = dt.getFullYear() + "-" + (dt.getMonth() + 1) + "-" + dt.getDate();
const time = dt.getHours().toString() + dt.getMinutes().toString();

export default {
    props: [],
    components: { IonContent, IonPage, IonButton, IonIcon, IonTextarea, IonModal, IonInput },
    data() {
        return {
            showOutletModal: false,
            filename: localStorage.getItem('id') + "_IN_" + date + "_" + time + '.jpg',
            selfie: null,
            visitId: null,
            akses_kamera: true,
            outlet_name: null,
            outlet_code: null,
            outlet_address: null,
            outlet_phone: null,
            outlet_owner: null,
            newOutletCode: null,
            newOutletName: null,
            newOutletPhone: null,
            newOutletOwner: null,
            newOutletAddress: null,
            statusOptions: [
                { value: 0, text: 'Nonaktif' },
                { value: 1, text: 'Aktif' },
            ],
            pic_outlet: null,
            images_visit_in: null,
            activity: null,
            keterangan: null,
            target_code: null,
            placement_code: null,
            placement_name: null,
            customer_placement: null,
            searchQuery: "",
            showDropdown: false,
            outletOptions: [],
            placementOptions: [],
            notifications: [],
            submitTime: '',
            pollingInterval: null, // Untuk menyimpan interval polling


        };
    },
    setup() {

        // camera setup
        (async () => {
            Camera.checkPermissions().then(async (r) => {
                // const toast = await toastController.create({
                //     message: r.camera,
                //     duration: 3000,
                //     position: 'top'
                // });
                // await toast.present();
                if (r.camera == 'denied') {
                    Camera.requestPermissions();
                }
            }).catch(async (e) => {
                const toast = await toastController.create({
                    // message: 'Hidupkan Location pada device anda.',
                    message: e,
                    duration: 3000,
                    position: 'top'
                });
                await toast.present();
            });
        })();

        const takePicture = async () => {
            try {
                const photo = await Camera.getPhoto({
                    quality: 90,
                    width: 1080,
                    height: 1920,
                    allowEditing: false,
                    resultType: CameraResultType.Uri,
                    source: CameraSource.Camera // Pastikan hanya kamera
                });
                return photo;
            } catch (error) {
                console.error("Gagal mengambil foto:", error);
                return null;
            }
        }

        return { takePicture, arrowBackCircle, storefrontSharp, closeSharp };
    },
    computed: {
        filteredOutlets() {
            return this.outletOptions.filter(outlet =>
                outlet.text.toLowerCase().includes(this.searchQuery.toLowerCase())
            );
        }
    },
    // watch: {
    //     placement_name(newValue) {
    //         if (newValue) {
    //         }
    //     }
    // },
    async mounted() {
        // this.getOutletName();
        this.getPlacement();
        this.getOutlet();
        this.checkFirstVisit();
        // this.startPolling(); // Mulai polling otomatis
        document.addEventListener("click", this.handleClickOutside);
    },
    beforeUnmount() {
        document.removeEventListener("click", this.handleClickOutside);
        clearInterval(this.pollingInterval); // Hentikan polling saat komponen dilepas
    },
    methods: {
        // startPolling() {
        //     this.pollingInterval = setInterval(() => {
        //         this.getOutlet(); // Ambil data outlet setiap 10 detik
        //     }, 10000);
        // },
        checkFirstVisit() {
            const today = new Date().toISOString().split('T')[0]; // Format YYYY-MM-DD
            const lastVisitDate = localStorage.getItem('lastVisitDate');

            if (lastVisitDate === today) {
                this.firstVisitOfDay = false;
            } else {
                this.firstVisitOfDay = true;
                localStorage.setItem('lastVisitDate', today);
            }

        },
        async addOutlet() {
            const loading = await loadingController.create({
                spinner: 'circles',
                message: 'Please wait...'
            });
            await loading.present();
            try {
                // Validasi input
                if (!this.newOutletName) {
                    const toast = await toastController.create({
                        message: 'Nama outlet tidak boleh kosong',
                        duration: 3000,
                        position: 'top'
                    });
                    await toast.present();
                    loading.dismiss();
                    return;
                }

                // Ambil kode outlet dari backend
                const response = await axios.get(process.env.VUE_APP_API_URL + 'mst/masterOutlet/getCode');
                // Pastikan kode outlet terbaca dengan benar
                let outletCode = response.data;
                if (typeof outletCode !== 'string') {
                    outletCode = response.data?.outlet_code || response.data?.data?.outlet_code;
                }
                outletCode = outletCode?.trim(); // Hilangkan whitespace

                if (!outletCode) {
                    throw new Error("Gagal mendapatkan kode outlet dari server");
                }
                // Buat objek data untuk dikirim
                const post = {
                    users_id: localStorage.getItem('id'),
                    outlet_name: this.newOutletName,
                    outlet_address: this.newOutletAddress,
                    outlet_phone: this.newOutletPhone,
                    outlet_owner: this.newOutletOwner,
                    outlet_code: outletCode,
                    status: 1,
                    created_by: localStorage.getItem('id')
                };
                // Kirim data ke backend
                const result = await axios.post(process.env.VUE_APP_API_URL + 'mst/masterOutlet/add', post);
                if (result.data.status) {
                    this.outletOptions.push({
                        id: outletCode,
                        text: this.newOutletName.toUpperCase()
                    });
                    const toast = await toastController.create({
                        message: 'Outlet berhasil ditambahkan',
                        duration: 3000,
                        position: 'top'
                    });
                    await toast.present();
                } else {
                    throw new Error(result.data.message || "Gagal menambahkan outlet");
                }
                // Reset input modal
                this.resetModalData();
                this.showOutletModal = false;
            } catch (e) {
                const errMessage = e.message || 'Terjadi kesalahan';
                // console.error("Error:", e);
                const toast = await toastController.create({
                    message: errMessage,
                    duration: 3000,
                    position: 'top'
                });
                await toast.present();
            } finally {
                loading.dismiss();
            }
        },
        closeModal() {
            this.resetModalData();
            this.showOutletModal = false;
        },

        resetModalData() {
            this.newOutletCode = null;
            this.newOutletName = null;
            this.newOutletPhone = null;
            this.newOutletOwner = null;
            this.newOutletAddress = null;
        },
        changeOutlet() {
            if (this.outlet_name) {
                this.outlet_code = this.outlet_name;
            } else {
                // console.warn('Outlet name tidak tersedia');
            }
        },
        routeTo: async function (e, url) {
            this.$router.push(url);
        },
        takePic: async function () {
            const pict = await this.takePicture();
            if (!pict) return; // Jika gagal, keluar dari fungsi
            this.selfie = pict.webPath;
            // create loading overlay
            const loading = await loadingController.create({
                message: 'Please wait...',
                spinner: 'circles',
            });
            await loading.present();
            const nameFile = this.filename;
            const dt = new Date();
            const uploadTime = dt.getHours() + ":" + dt.getMinutes() + ":" + dt.getSeconds();
            this.submitTime = uploadTime;
            axios.get(this.selfie, { responseType: "blob" })
                .then(async function (response) {
                    const reader = new FileReader();
                    reader.readAsDataURL(response.data);
                    reader.onloadend = function () {
                        const base64data = reader.result;
                        const splitting = base64data.split(";");
                        const post = {
                            img: splitting[1].substr(7), // splitting blob to get base64
                            name: nameFile,
                        };
                        axios.post(process.env.VUE_APP_API_URL + "trx/visit/upload", post)
                            .then((res) => console.log(res))
                            .catch((err) => console.log(err));
                    };
                })
                .finally(() => {
                    loading.dismiss();
                });
        },
        visit: async function () {
            const loading = await loadingController.create({
                spinner: 'circles',
                message: 'Please wait...'
            });
            await loading.present();
            // Ambil ID pengguna dari localStorage
            const userId = localStorage.getItem('id');
            if (!userId) {
                // console.error("Error: users_id tidak ditemukan di localStorage!");
                const toast = await toastController.create({
                    message: "Gagal mendapatkan ID pengguna, silakan login ulang.",
                    duration: 3000,
                    position: "top",
                });
                await toast.present();
                loading.dismiss();
                return;
            }
            // Ambil waktu saat ini
            const dt = new Date();
            const date = dt.getFullYear() + "-" + String(dt.getMonth() + 1).padStart(2, '0') + "-" + String(dt.getDate()).padStart(2, '0');
            const time = String(dt.getHours()).padStart(2, '0') + ":" +
                String(dt.getMinutes()).padStart(2, '0') + ":" +
                String(dt.getSeconds()).padStart(2, '0');
            const weekday = ["Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"];
            const d = new Date();
            const post = {
                day: weekday[d.getDay()],
                visit_date: date,
                visit_time_in: time, // Format H:i:s
                visit_latitude_in: String(this.coordinates?.coords?.latitude || ''),
                visit_longitude_in: String(this.coordinates?.coords?.longitude || ''),
                images_visit_in: this.filename,
                outlet_code: this.outlet_code,
                activity: this.activity,
                keterangan: this.keterangan,
                pic_outlet: this.pic_outlet,
                users_id: userId,
                created_by: userId,
            };
            await axios.post(process.env.VUE_APP_API_URL + 'trx/visit/add', post)
                .then(async (r) => {
                    if (r.data.status) {
                        const toast = await toastController.create({
                            message: 'Anda berhasil melakukan visit',
                            duration: 3000,
                            position: 'top',
                        });
                        await toast.present();
                        loading.dismiss();
                        // **Set first visit done agar Morning Meeting tidak muncul lagi**
                        localStorage.setItem('firstVisitDone', 'true');
                        this.firstVisitOfDay = false;
                        setTimeout(() => {
                            window.location.replace('/visit');
                        }, 100);
                    }
                }).catch(async (e) => {
                    const err = e.response?.data || { message: 'Terjadi kesalahan' };
                    loading.dismiss();
                    const toast = await toastController.create({
                        message: err.message,
                        duration: 3000,
                        position: 'top',
                    });
                    await toast.present();
                });
        },
        back: function () {
            this.$router.back();
        },
        async getOutlet() {
            try {
                const response = await axios.get(
                    process.env.VUE_APP_API_URL +
                    "mst/masterOutlet/getOutletByUserId/" +
                    localStorage.getItem("id")
                );

                if (response.data.status === false || !response.data.data || response.data.data.length === 0) {
                    this.outletOptions = [{
                        id: null,
                        text: "Belum memiliki outlet"
                    }];

                    const toast = await toastController.create({
                        message: "Belum memiliki outlet",
                        duration: 3000,
                        position: "top"
                    });
                    await toast.present();
                } else {
                    const activeOutlets = response.data.data.filter(item => item.status === 1);

                    if (activeOutlets.length === 0) {
                        this.outletOptions = [{
                            id: null,
                            text: "Belum memiliki outlet"
                        }];

                        const toast = await toastController.create({
                            message: "Belum memiliki outlet",
                            duration: 3000,
                            position: "top"
                        });
                        await toast.present();
                    } else {
                        this.outletOptions = activeOutlets.map(item => ({
                            id: item.outlet_code,
                            text: item.outlet_name.toUpperCase()
                        }));
                    }
                }
            } catch (e) {
                console.error(e);
                const toast = await toastController.create({
                    message: "Data outlet tidak ditemukan.",
                    duration: 3000,
                    position: "top"
                });
                await toast.present();
            }
        },
        selectOutlet(outlet) {
            this.outlet_code = outlet.id;
            this.searchQuery = outlet.text;
            this.showDropdown = false;
        },
        // Tutup dropdown saat klik di luar
        handleClickOutside(event) {
            if (this.$refs.dropdown && !this.$refs.dropdown.contains(event.target)) {
                this.showDropdown = false;
            }
        },
        async getPlacement() {
            try {
                const response = await axios.get(process.env.VUE_APP_API_URL + 'mst/masterCustomerPlacement/getPlacement/' + localStorage.getItem('id'));
                const data = response.data.data;
                const filtered = data.filter(item => item.status !== 0);
                this.placementOptions = filtered.map(item => ({
                    text: item.customer_placement.toUpperCase(),
                    id: item.placement_code
                }));
                // Pastikan data placement_name sudah terisi
                if (filtered.length > 0) {
                    this.placement_code = filtered[0].placement_code;
                    this.placement_name = filtered[0].customer_placement.toUpperCase(); // untuk ditampilkan
                }
            } catch (e) {
                const err = e.response?.data || { message: "Terjadi kesalahan" };
                const toast = await toastController.create({
                    message: err.message,
                    duration: 3000,
                    position: 'top'
                });
                await toast.present();
            }
        },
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

/* Styling dropdown agar lebih rapi */
.form {
    position: relative;
    /* Tambahkan ini agar dropdown tetap dalam konteks form */
    width: 100%;
    /* Pastikan form menyesuaikan dengan parent */
}

.dropdown-list {
    position: absolute;
    top: 100%;
    /* Pastikan dropdown muncul di bawah input */
    left: 0;
    width: 100%;
    /* Lebar dropdown sama dengan input */
    background: white;
    border: 1px solid #c276f2;
    border-radius: 5px;
    max-height: 200px;
    overflow-y: auto;
    z-index: 1000;
    /* Pastikan dropdown tidak tertutup elemen lain */
}

.dropdown-item {
    padding: 10px;
    border-bottom: 1px solid #c276f2;
    cursor: pointer;
    display: block;
    /* Pastikan tiap item dalam satu baris */
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
}

.dropdown-item:hover {
    background: #f0f0f0;
}
</style>
