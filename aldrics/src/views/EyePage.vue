<template>
  <ion-page>
    <ion-header class="artifact-header">
      <ion-toolbar class="arcane-toolbar">
        <ion-title class="artifact-title">El Ojo de Aldric</ion-title>
        <ion-buttons slot="start">
          <ion-back-button default-href="/" @click="disconnect" text=""></ion-back-button>
        </ion-buttons>
      </ion-toolbar>
    </ion-header>

    <ion-content  class="artifact" :fullscreen="true">
        <div class="content-wrapper">
            <h2 class="list-header">Acción Principal</h2>
            <ion-picker>
                <ion-picker-column @ionChange="directionChanged($event)" value="S">
                    <ion-picker-column-option value="N">Norte</ion-picker-column-option>
                    <ion-picker-column-option value="NE">Nor-Este</ion-picker-column-option>
                    <ion-picker-column-option value="E">Este</ion-picker-column-option>
                    <ion-picker-column-option value="SE">Sur-Este</ion-picker-column-option>
                    <ion-picker-column-option value="S">Sur</ion-picker-column-option>
                    <ion-picker-column-option value="SW">Sur-Oeste</ion-picker-column-option>
                    <ion-picker-column-option value="W">Oeste</ion-picker-column-option>
                    <ion-picker-column-option value="NW">Nor-Oeste</ion-picker-column-option>
                </ion-picker-column>

                <ion-picker-column @ionChange="placeChanged($event)" value="5">
                    <ion-picker-column-option value="1">Villa</ion-picker-column-option>
                    <ion-picker-column-option value="2">Pueblo</ion-picker-column-option>
                    <ion-picker-column-option value="3">Ciudad</ion-picker-column-option>
                    <ion-picker-column-option value="4">Montaña</ion-picker-column-option>
                    <ion-picker-column-option value="5">Bosque</ion-picker-column-option>
                    <ion-picker-column-option value="6">Desierto</ion-picker-column-option>
                    <ion-picker-column-option value="7">Templo</ion-picker-column-option>
                    <ion-picker-column-option value="8">Fortaleza</ion-picker-column-option>
                </ion-picker-column>
            </ion-picker>
            <button id="scan-btn" :disabled="isSendButtonDisabled" @click="actionSend" class="rune-button full-width">
                    Enviar Destino
                </button>
            <h2 class="list-header">Acciones Individuales</h2>
            <div class="action-stack">
                <button id="scan-btn" :disabled="isScanButtonDisabled" @click="actionScan" class="rune-button full-width">
                    Buscar Destino
                </button>
            </div>
            <h2 class="list-header">Estado del Artefacto</h2>
            <p>
                Conección: {{ statusText }}<br><br>
                Acción Actual: N/A <br><br>
                ID Mágico: {{ props.id }}<br><br>
                Versión Mágica: v0.1.1<br><br>
            </p>
        </div>

    </ion-content>

    <ion-footer class="artifact-footbar">
      <ion-toolbar>
        <!-- Use "expand" to make the button full width -->
         <div class="content-wrapper">
           <div class="action-stack">
             <button id="disconnect-artifacts-btn" :disabled="isDisconnectButtonDisabled" @click="disconnect" class="rune-button rune-button-warn full-width">
               Desconectar Artefacto
              </button>
            </div>
          </div>
      </ion-toolbar>
    </ion-footer>
  </ion-page>
</template>

<script setup lang="ts">
import {
  useIonRouter,
  IonBackButton,
  IonButtons,
  IonButton,
  IonContent,
  IonHeader,
  IonIcon,
  IonItem,
  IonLabel,
  IonPage,
  IonTitle,
  IonToolbar,
  IonPicker, 
  IonPickerColumn, 
  IonPickerColumnOption
} from '@ionic/vue';
import { ref, onMounted } from 'vue';
import { BleClient, numbersToDataView, textToDataView } from '@capacitor-community/bluetooth-le';

const content = ref();
const props = defineProps({
  id: {
    type: String,
    required: true
  }
});

const ionRouter = useIonRouter();

const ALDRICS_SERVICE = '0000ffe0-0000-1000-8000-00805f9b34fb';
const ALDRICS_CHARACTERISTIC = '0000ffe1-0000-1000-8000-00805f9b34fb';

const selectedDirection = ref('S');
const selectedPlace = ref('5');

const isScanButtonDisabled = ref(false);
const isSendButtonDisabled = ref(false);
const isDisconnectButtonDisabled = ref(false);

// Access the parameter in your script
console.log('User ID:', props.id);
const statusText = ref('No conectado');
onMounted(() => {
    initializeBluetooth().then(() => {
        connectArtifact(props.id);
    });
})
const actionScan = () => {
  console.log('Scanning for artifacts...');
};

const directionChanged = (event: any) => {
    selectedDirection.value = event.detail.value;
    console.log('Selected direction:', selectedDirection.value);
};

const placeChanged = (event: any) => {
    selectedPlace.value = event.detail.value;
    console.log('Selected place:', selectedPlace.value);
};

const actionSend = async () => {
    try {
        isSendButtonDisabled.value = true;
        statusText.value = 'Enviando destino...';
        await sendDestination();
        statusText.value = 'Destino enviado';
    } catch (error: any) {
        console.error('Failed to send destination:', error);
        statusText.value = 'Error al enviar destino';
    } finally {
        isSendButtonDisabled.value = false;
    }
};
const sendDestination = async () => {
  console.log('Sending destination...');

  try {
    console.log('Test send');
    await BleClient.write(
      props.id,
      ALDRICS_SERVICE,
      ALDRICS_CHARACTERISTIC,
      numbersToDataView([1, 0])
    );
    const btCommand = `CMD_MOVE_TO_0${selectedPlace.value}_${selectedDirection.value}`;
    console.log('Command to send:', btCommand);
    
    const data: DataView = textToDataView(btCommand);
    await BleClient.write(
      props.id,
      ALDRICS_SERVICE,
      ALDRICS_CHARACTERISTIC,
      data
    );
  } catch (error: any) {
    // Detailed logging is your best friend in mobile dev
    console.error('Error writing to characteristic:', error);
    console.error('Error Details:', JSON.stringify(error));
    throw error;
  }
};
    const disconnect = () => {
        disconectArtifact(props.id);
        if (ionRouter.canGoBack()) {
          ionRouter.back();
        } else {
          // Handle cases where there is no history to go back to (e.g., redirect to home)
          ionRouter.push('/home');
        }
    };

    const disconectArtifact = async (deviceId: string) => {
        try{
          console.log('Disconnecting artifact with ID:', deviceId);
          await BleClient.disconnect(deviceId);
        } catch (error) {
          console.error('Failed to disconnect artifact:', error);
        }
    };
    const connectArtifact = async (deviceId: string) => {
      try {
        await BleClient.connect(deviceId, () => {
          console.log('Device disconnected');
        });
        // This is the most important line for Android
        await BleClient.discoverServices(deviceId);
        console.log('Connected to artifact with ID:', deviceId);
        statusText.value = 'Conectado';
      } catch (error) {
        console.error('Failed to connect to artifact:', error);
        statusText.value = 'Conexión fallida';
      }
    };

    const initializeBluetooth = async () => {
      try {
        await BleClient.initialize();
        const isEnabled = await BleClient.isEnabled();
        if (!isEnabled) {
          await BleClient.requestEnable();
        }
      } catch (error) {
        console.error('Bluetooth initialization failed:', error);
      }
    };
</script>