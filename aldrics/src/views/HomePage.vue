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
        <ion-item v-for="device in devices" :key="device.deviceId">
          <ion-label>
            <h2>{{ device.name || 'Unknown Artifact' }}</h2>
            <p>{{ device.deviceId }}</p>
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


<!---
<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar>
        <ion-title>The App of Aldrin</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Blank</ion-title>
        </ion-toolbar>
      </ion-header>

      <div id="container">
        <strong>Ready to create an app?</strong>
        <p>Start with Ionic <a target="_blank" rel="noopener noreferrer" href="https://ionicframework.com/docs/components">UI Components</a></p>
      </div>
      <ion-button router-link="/new">Navigate</ion-button>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { IonButton, IonContent, IonHeader, IonPage, IonTitle, IonToolbar } from '@ionic/vue';
</script>

<style scoped>
#container {
  text-align: center;
  
  position: absolute;
  left: 0;
  right: 0;
  top: 50%;
  transform: translateY(-50%);
}

#container strong {
  font-size: 20px;
  line-height: 26px;
}

#container p {
  font-size: 16px;
  line-height: 22px;
  
  color: #8c8c8c;
  
  margin: 0;
}

#container a {
  text-decoration: none;
}
</style>
--->