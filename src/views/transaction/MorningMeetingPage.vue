<template>
    <ion-page>
        <ion-content :fullscreen="true">

            <div id="selfie-container">
                <!-- <img src="@/assets/img/selfie.png" class="image-selfie" alt="selfie image" /> -->
                <div class="tx-left">
                    <ion-icon :icon="arrowBackCircle" @click="back" />
                </div>
            </div>

            <div id="dashboard-container">
                <!-- <div v-if="selfie != null" class="foto-selfie">
                    <img :src="selfie" alt="Foto Selfie" />
                </div>-->
                <!-- Tampilkan foto selfie hanya jika bukan 'Tidak Ada MM' -->
                <div v-if="selfie != null && status_kehadiran !== 'Tidak Ada MM'" class="foto-selfie">
                    <img :src="selfie" alt="Foto Selfie" />
                </div>

                <!-- <div class="btn-selfie" @click.prevent="takePic" v-if="akses_kamera == true && locate != null">
                    <label>Ambil gambar</label>
                    <img src="@/assets/img/cam.png" alt="Camera" />
                </div> -->


                <!-- Tombol ambil gambar juga hanya jika bukan 'Tidak Ada MM' -->
                <div class="btn-selfie" @click.prevent="takePic"
                    v-if="akses_kamera === true && locate != null && status_kehadiran !== 'Tidak Ada MM'">
                    <label>Ambil gambar</label>
                    <img src="@/assets/img/cam.png" alt="Camera" />
                </div>


                <div class="locate-container">
                    <label for="">Lokasi saat ini</label>
                    <iframe
                        style="border-radius: 20px; border: #FFF 1px solid; margin-bottom: 30px;pointer-events: none;"
                        height="200px" width="100%"
                        :src="'https://maps.google.com/maps?q=' + locate + '&t=&z=18&ie=UTF8&iwloc=&output=embed'" />

                    <div v-if="locateName != null" class="locate-content">
                        <!-- Pastikan GPS Anda aktif -->
                        {{ locateName }}
                    </div>
                    <!-- <div v-else class="locate-content">
                        {{ locateName }}
                    </div> -->
                </div>
                <div class="form">
                    <label>Morning Meeting</label>
                    <!-- <IonSelect v-model="status_kehadiran" :options="meetingOptions"
                        @update:modelValue="handleStatusChange" full /> -->
                    <IonSelect v-model="status_kehadiran" :options="meetingOptions" full akses_kamera=true; />
                    <!-- <ionInput v-model="status_kehadiran" full akses_kamera=true; style="text-transform: uppercase;"
                        readonly /> -->
                </div>
                <!-- <div class="form" v-if="terlambat">
                    <label>Alasan datang terlambat</label>
                    <IonTextarea v-model="keterangan" full />
                </div> -->

                <div class="tx-center">
                    <!-- <IonButton type="button" @click="absen">Hadir</IonButton> -->
                    <!-- <IonButton v-if="selfie != null && locate != null" type="button" @click="morningMeeting">Submit
                    </IonButton> -->
                    <IonButton
                        v-if="status_kehadiran === 'Tidak Ada MM' || (status_kehadiran && selfie && selfie !== 'null' && locate)"
                        type="button" @click="morningMeeting">
                        Submit
                    </IonButton>

                </div>
            </div>
        </ion-content>
    </ion-page>
</template>

<script>
// import systems
import { IonContent, IonPage, toastController, loadingController, IonIcon, IonSelectOption } from '@ionic/vue';
import { Camera, CameraResultType } from '@capacitor/camera';
import { Geolocation } from '@capacitor/geolocation';
import axios from 'axios';
import { arrowBackCircle } from 'ionicons/icons'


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
    components: {
        IonContent,
        IonPage,
        IonButton,
        IonIcon,
        // IonTextarea,
        // IonInput,
        IonSelect
    },
    data() {
        return {
            filename: localStorage.getItem('id') + "_IN_" + date + "_" + time + '.jpg',
            selfie: null,
            locate: null,
            coordinates: null,
            mm_longitude_in: null,
            mm_latitude_in: null,
            mm_date: null,
            status_kehadiran: null,
            keterangan: null,
            terlambat: 0,
            meetingId: null,
            akses_kamera: true,
            meetingOptions: [
                { value: 'Tidak Hadir', text: 'Tidak Hadir' },
                { value: 'Hadir', text: 'Hadir' },
                { value: 'Tidak Ada MM', text: 'Tidak Ada MM' },
                // { value: 'Terlambat', text: 'Terlambat' },
            ],
            locateName: '',
            submitTime: '',
        };
    },
    setup() {

        // gps setup
        const printCurrentPosition = async () => {
            const coordinates = await Geolocation.getCurrentPosition({ enableHighAccuracy: true, timeout: 1000 });
            return coordinates;
        };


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
            return await Camera.getPhoto({
                quality: 90,
                width: 1080,
                height: 1920,
                allowEditing: false,
                resultType: CameraResultType.Uri,
                direction: 'FRONT',
                source: 'CAMERA'
            });
        }

        return { takePicture, printCurrentPosition, arrowBackCircle };
    },
    async mounted() {
        // this.getJadwal();
        // this.getJadwalOption();
        // this.getSiteConfig();

        const loading = await loadingController
            .create({
                message: 'Mencari lokasi...',
                spinner: 'circles',
            });
        loading.present();

        // gps get coordinates
        this.coordinates = await this.printCurrentPosition();

        let ltlg = null,
            i = 0;
        const intv = setInterval(async () => {

            this.coordinates = await this.printCurrentPosition();
            console.log(this.coordinates.coords.accuracy)

            if (this.coordinates != null) {

                ltlg = this.coordinates.coords.latitude + "," + this.coordinates.coords.longitude;

                if (this.coordinates.coords.accuracy <= 50000) {
                    this.locate = ltlg;
                    loading.dismiss();
                    // get data from open maps
                    // (async () => {
                    const uri = 'https://nominatim.openstreetmap.org/search?q=' + ltlg + '&format=json&polygon_geojson=1&addressdetails=1';

                    this.locateName = await axios.get(uri).then(async (r) => {
                        if (r.status == 200) {
                            // const toast = await toastController.create({
                            //     message: 'Berhasil mengambil informasi lokasi',
                            //     duration: 3000,
                            //     position: 'top'
                            // });
                            // await toast.present();
                            loading.dismiss();

                            return r.data[0].display_name;
                        } else {
                            const toast = await toastController.create({
                                message: 'Gagal mengambil informasi lokasi',
                                duration: 3000,
                                position: 'top'
                            });
                            await toast.present();
                            return;
                        }
                    }).catch(async (e) => {
                        if (e.code == 'ERR_NETWORK') {
                            loading.dismiss();
                            const toast = await toastController.create({
                                message: 'Tidak dapat menampilkan nama lokasi.',
                                duration: 3000,
                                position: 'top'
                            });
                            await toast.present();
                            return 'Tidak dapat menampilkan nama lokasi.';
                        }
                    });
                    // })()

                    clearInterval(intv);
                }
            }
            i++;

            if (i > 5) {
                clearInterval(intv);

                const toast = await toastController.create({
                    message: 'Gagal mengambil informasi lokasi',
                    duration: 3000,
                    position: 'top'
                });
                await toast.present();
                loading.dismiss();

                setTimeout(this.$router.go(-1), 2000);
            }
        }, 1000);

    },
    methods: {
        handleStatusChange(value) {
            this.terlambat = value === "Terlambat" ? 1 : 0;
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
                        axios.post(process.env.VUE_APP_API_URL + "trx/meeting/upload", post)
                            .then((res) => console.log(res))
                            .catch((err) => console.log(err));
                    };
                })
                .finally(() => {
                    loading.dismiss();
                });
        },
        morningMeeting: async function () {
            const loading = await loadingController.create({
                spinner: 'circles',
                message: 'Please wait...',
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

            if (this.terlambat == 1) {
                const izin = {
                    day: weekday[d.getDay()],
                    status_kehadiran: this.status_kehadiran,
                    // keterangan: this.keterangan,
                    mm_date: date,
                    mm_latitude_in: String(this.coordinates?.coords?.latitude || ''),
                    mm_longitude_in: String(this.coordinates?.coords?.longitude || ''),
                    users_id: userId,
                    created_by: userId,
                };

                await axios.post(process.env.VUE_APP_API_URL + 'trx/meeting/add', izin)
                    .then((r) => {
                        this.meetingId = r.data.data;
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
            }

            const imgName = this.filename;
            const post = {
                day: weekday[d.getDay()],
                mm_date: date,
                mm_time_in: time, // Format sudah benar H:i:s
                mm_latitude_in: String(this.coordinates?.coords?.latitude || ''),
                mm_longitude_in: String(this.coordinates?.coords?.longitude || ''),
                images_in: imgName,
                workhour_code: this.workhour_code,
                status_kehadiran: this.status_kehadiran,
                // keterangan: this.keterangan,
                users_id: userId,
                created_by: userId,
            };

            await axios.post(process.env.VUE_APP_API_URL + 'trx/meeting/add', post)
                .then(async (r) => {
                    if (r.data.status) {
                        const toast = await toastController.create({
                            message: 'Anda berhasil Morning Meeting',
                            duration: 3000,
                            position: 'top',
                        });

                        loading.dismiss();
                        await toast.present();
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
</style>
