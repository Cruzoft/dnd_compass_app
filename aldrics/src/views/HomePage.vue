<template>
  <ion-page>
    <ion-header class="arcane-header">
      <ion-toolbar class="arcane-toolbar">
        <ion-title class="artifact-title">La App de Aldric</ion-title>
      </ion-toolbar>
    </ion-header>
    <ion-content :fullscreen="true" class="arcane-container">
      <div class="content-wrapper">
        <div class="artifact-list-container">
          <h2 class="list-header">Artefactos Arcanos</h2>
          
          <div id="state-txt" v-if="devices.length === 0" class="empty-state">
            {{ statusText }}
          </div>
          <!--
          <div class="artifact-card">
            <div class="artifact-info">
              <h3>Misterious_Artifact</h3>
              <code>00:00:00:00:AA:AA</code>
            </div>
            <button class="rune-button" @click="connect(device)">
              <ion-icon :icon="bluetooth" size="large"/>
            </button>
          </div>-->
          <div v-for="device in devices" :key="device.deviceId" class="artifact-card">
            <div class="artifact-info">
              <h3>{{ device.name || 'Unknown Artifact' }}</h3>
              <code>{{ device.deviceId }}</code>
            </div>
            <button class="rune-button" @click="connect(device)">
              <ion-icon :icon="bluetooth" size="large"/>
            </button>
          </div>
        </div>
          <!--<ion-button @click="$router.push('/new')" class="rune-button full-width outline">
            Navigate to Compass
          </ion-button>-->


      </div>
    </ion-content>

    <ion-footer>
      <ion-toolbar>
        <!-- Use "expand" to make the button full width -->
         <div class="content-wrapper">
           <div class="action-stack">
             <button id="seek-artifacts-btn" :disabled="isSeekButtonDisabled" @click="findArtifacts" class="rune-button full-width">
               <ion-icon :icon="search"/>Detectar Artefactos
              </button>
            </div>
          </div>
      </ion-toolbar>
    </ion-footer>
  </ion-page>
</template>


<script lang="ts">
import { defineComponent, ref } from 'vue';
import { IonIcon,IonPage, IonHeader, IonToolbar, IonTitle, IonContent, IonFooter, IonButton, IonList, IonItem, IonLabel, IonListHeader } from '@ionic/vue';
import { BluetoothLe, numberToUUID } from '@capacitor-community/bluetooth-le';
import { useRouter } from 'vue-router'; // Import useRouter
import { bluetooth, search } from 'ionicons/icons'; // Import specific icons

export default defineComponent({
  name: 'HomePage',
  components: { IonPage, IonContent, IonFooter, IonHeader, IonToolbar, IonTitle, IonButton, IonList, IonItem, IonLabel, IonListHeader, IonIcon },
  setup() {
    const router = useRouter(); // Get the router instance

    const devices = ref<any[]>([]);
    const ALDRICS_SERVICE = numberToUUID(0xFFE0);

    const statusText = ref('Sin rastros de magia cercanos...');
    const isSeekButtonDisabled = ref(false);

    const findArtifacts = async () => {
      await initializeBluetooth();
      await startScan();
    };

    const initializeBluetooth = async () => {
      try {
        statusText.value = 'Iniciando sensores mágicos...';
        isSeekButtonDisabled.value = true;
        await BluetoothLe.initialize();
        const isEnabled = await BluetoothLe.isEnabled();
        if (!isEnabled.value) {
          await BluetoothLe.requestEnable();
        }
      } catch (error) {
        statusText.value = 'Sin rastros de magia cercanos...';
        isSeekButtonDisabled.value = false;
        console.error('Bluetooth initialization failed:', error);
      }
    };

    const startScan = async () => {
      devices.value = [];
      try {
        statusText.value = 'Buscando rastros de magia...';
        await BluetoothLe.requestLEScan({ services: [ALDRICS_SERVICE] });
        BluetoothLe.addListener('onScanResult', (result) => {
          if (result.device && !devices.value.some(d => d.deviceId === result.device.deviceId)) {
            devices.value.push(result.device);
          }
        });
        setTimeout(async () => { 
          await BluetoothLe.stopLEScan();
          statusText.value = 'Sin rastros de magia cercanos...';
          isSeekButtonDisabled.value = false;
          console.log('Scanning stopped');
      }, 5000);
      } catch (error) {
        statusText.value = 'Sin rastros de magia cercanos...';
        isSeekButtonDisabled.value = false;
        console.error('Scan failed:', error);
      }
    };

    const connect = (device: any) => {
      /*console.log("Binding to artifact:", device.name || 'Unknown Artifact');*/
      router.push({ 
        name: 'Eye', 
        params: { id: device.deviceId } 
      });
    };

    return { devices, statusText, isSeekButtonDisabled, findArtifacts, connect, bluetooth, search };
  }
});
</script>

<style scoped>

</style>

<!-- 
<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>The App of Aldric</ion-title>
      </ion-toolbar>
    </ion-header>
    <ion-content :fullscreen="true">
      <ion-button @click="findArtifacts">Search for Artifacts</ion-button>
      <ion-button router-link="/new">Navigate</ion-button>
      <ion-list>
        <ion-list-header>
          <ion-label>Arcane Artifacts Found</ion-label>
        </ion-list-header>
        
          <ion-label>
            <h2>Misterious_Artifact</h2>
            <p>00:00:00:00:00:AA</p>
            <ion-button class="rune-button">Connect</ion-button>
          </ion-label>
        <ion-item v-for="device in devices" :key="device.deviceId">
          <ion-label>
            <h2>{{ device.name || 'Unknown Artifact' }}</h2>
            <p>{{ device.deviceId }}</p>
            <ion-button>Connect</ion-button>
          </ion-label>
        </ion-item>
      </ion-list>
    </ion-content>
  </ion-page>
</template>

<script lang="ts">
import { defineComponent, ref } from 'vue';

import { BluetoothLe, numberToUUID } from '@capacitor-community/bluetooth-le';
import { IonPage, IonHeader, IonToolbar, IonTitle, IonContent, IonButton, IonList, IonItem, IonLabel, IonListHeader } from '@ionic/vue';

export default defineComponent({
  name: 'HomePage',
  components: {
    IonPage,
    IonHeader,
    IonToolbar,
    IonTitle,
    IonContent,
    IonButton,
    IonList,
    IonItem,
    IonLabel,
    IonListHeader
  },
  setup() {
    const devices = ref<any[]>([]);

    const ALDRICS_SERVICE = numberToUUID(0xFFE0);

    // This is a functions that initializes Bluetooth and starts scanning for devices
    const findArtifacts = async () => {
      await initializeBluetooth();
      await startScan();
    };

    const initializeBluetooth = async () => {
      try {
        await BluetoothLe.initialize();
        const isEnabled = await BluetoothLe.isEnabled();
        if (!isEnabled.value) {
          await BluetoothLe.requestEnable();
        }
        console.log('Bluetooth initialized and enabled');
      } catch (error) {
        console.error('Bluetooth initialization failed:', error);
      }
    };

    const startScan = async () => {
      devices.value = [];
      try {
        await BluetoothLe.requestLEScan({ 
          services: [ALDRICS_SERVICE]
        });
        console.log('Scanning started');

        // Listen for scan results
        BluetoothLe.addListener('onScanResult', (result) => {
          if (result.device && !devices.value.some(d => d.address === result.device.deviceId)) {
            devices.value.push(result.device);
          }
        });

        // Stop scanning after a few seconds
        setTimeout(async () => {
          await BluetoothLe.stopLEScan();
          console.log('Scanning stopped');
        }, 5000);

      } catch (error) {
        console.error('Scan failed:', error);
      }
    };

    return {
      devices,
      findArtifacts,
      initializeBluetooth,
      startScan
    };
  }
});
</script>

<style scoped>
</style>
-->