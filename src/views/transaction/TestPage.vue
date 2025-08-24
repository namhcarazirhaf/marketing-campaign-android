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

                <div class="form">
                    <label>Lokasi Kerja</label>
                    <IonSelect v-model="placement_code" :options="placementOptions" full style="text-transform: uppercase;" />

                </div>
                <div class="form">
                    <label>Outlet Visit</label>
                    <IonSelect v-model="outlet_code" :options="outletOptions" full style="text-transform: uppercase;" />

                </div>


                <!-- <div class="form">
                    <label>Target Visit</label>
                    <IonSelect v-model="target_code" :options="targetOptions" full />
                </div> -->
                <div class="form">
                    <label>Activity</label>
                    <IonTextarea v-model="activity" full />
                </div>
                <div class="form">
                    <label>Keterangan</label>
                    <IonTextarea v-model="keterangan" full />
                </div>
                <div class="form">
                    <label>PIC Outlet</label>
                    <IonTextarea v-model="pic_outlet" full />
                </div>
                <!-- <div class="form" v-if="firstVisitOfDay">
                    <label>Morning Meeting</label>
                    <IonTextarea v-model="status_kehadiran" full />
                </div> -->
                <div class="tx-center">
                    <IonButton v-if="outlet_code" @click="visit">Submit</IonButton>
                </div>
            </div>
        </ion-content>
    </ion-page>
</template>


<script>
// import systems
import { IonContent, IonPage, toastController, loadingController, IonIcon } from '@ionic/vue';
import { Camera, CameraResultType } from '@capacitor/camera';
// import { Geolocation } from '@capacitor/geolocation';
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
    components: { IonContent, IonPage, IonButton, IonIcon, IonTextarea, IonSelect },
    data() {
        return {
            filename: localStorage.getItem('id') + "_IN_" + date + "_" + time + '.jpg',
            selfie: null,
            visitId: null,
            akses_kamera: true,
            outlet_name: null,
            outlet_code: null,
            pic_outlet: null,
            activity: null,
            keterangan: null,
            target_code: null,
            placement_code: null,
            customer_placement: null,
            outletOptions: [],
            placementOptions: [],
            submitTime: '',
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

        return { takePicture, arrowBackCircle };
    },
    async mounted() {
        // this.getOutletName();
        this.getOutlet();
        this.getPlacement();
        this.checkFirstVisit();
    },

    methods: {
        checkFirstVisit() {
            const today = new Date().toISOString().split('T')[0]; // Format YYYY-MM-DD
            const lastVisitDate = localStorage.getItem('lastVisitDate');

            console.log("Today:", today);
            console.log("Last Visit Date:", lastVisitDate);

            if (lastVisitDate === today) {
                this.firstVisitOfDay = false;
            } else {
                this.firstVisitOfDay = true;
                localStorage.setItem('lastVisitDate', today);
            }

            console.log("First Visit of Day:", this.firstVisitOfDay);
        },
        changeOutlet() {
            if (this.outlet_name) {
                this.outlet_code = this.outlet_name;
                console.log('Outlet Code:', this.outlet_code);
            } else {
                console.warn('Outlet name tidak tersedia');
            }
        },
        routeTo: async function (e, url) {
            this.$router.push(url);
        },
        takePic: async function () {
            const pict = await this.takePicture();
            this.selfie = pict.webPath;

            // create loading overlay
            const loading = await loadingController
                .create({
                    message: 'Please wait...',
                    spinner: 'circles',
                });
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
                            // splitting blob to get base64
                            img: splitting[1].substr(7),
                            name: nameFile,
                        }
                        axios.post(process.env.VUE_APP_API_URL + 'trx/visit/upload', post)
                            .then((res) => console.log(res))
                            .catch((err) => console.log(err));
                    };
                });
        },
        visit: async function () {
            const loading = await loadingController.create({
                spinner: 'circles',
                message: 'Please wait...'
            });
            await loading.present();

            const dt = new Date();
            const date = dt.getFullYear() + "-" + (dt.getMonth() + 1) + "-" + dt.getDate();
            const time = dt.toLocaleTimeString('en-GB');

            const post = {
                users_id: localStorage.getItem('id'),
                visit_date: date,
                visit_time_in: this.time,
                keterangan: this.keterangan,
                activity: this.activity,
                pic_outlet: this.pic_outlet,
                images_visit_in: this.filename,
                outlet_code: this.outlet_code,
                created_by: localStorage.getItem('id')
            };

            console.log("Data yang dikirim:", post);

            await axios.post(process.env.VUE_APP_API_URL + 'trx/visit/add', post)
                .then(async (r) => {
                    if (r.data.status) {
                        const toast = await toastController.create({
                            message: 'Anda berhasil melakukan visit',
                            duration: 3000,
                            position: 'top'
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
                    const err = e.response.data;
                    loading.dismiss();
                    const toast = await toastController.create({
                        message: err.message,
                        duration: 3000,
                        position: 'top'
                    });
                    await toast.present();
                });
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
        },

        getPlacement: function () {
            return axios.get(process.env.VUE_APP_API_URL + 'mst/masterCustomerPlacement/show') 
                .then(async (r) => {  
                    const data = r.data.data;
                    console.log("Data Placement:", data);

                    // Filter hanya target yang statusnya bukan 0
                    this.placementOptions = data
                        .filter(item => item.status !== 0) // Hanya ambil yang status ≠ 0
                        .map(item => ({
                            text: item.customer_placement,
                            value: item.placement_code
                        }));

                    console.log("Filtered Placement Options:", this.placementOptions);
                })
                .catch(async (e) => {
                    const err = e.response.data;
                    console.log("Error Fetching Targets:", err);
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
</style>
