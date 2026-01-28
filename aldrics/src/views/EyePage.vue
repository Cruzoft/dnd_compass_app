<template>
  <ion-page>
    <ion-header class="artifact-header">
      <ion-toolbar hideBackButton="true" class="arcane-toolbar">
        <ion-title class="arcane-title artifact-title"><ion-icon :icon="compassOutline"></ion-icon>El Ojo de Aldric</ion-title>
        <div class="status-bar">~ {{ statusText }} ~</div>
      </ion-toolbar>
    </ion-header>

    <ion-content  class="artifact" :fullscreen="true">
        <div class="content-wrapper">
            <h2 class="list-header">Accionar</h2>
            <div class="action-stack">
                <button id="open-modal" class="rune-button full-width">
                    <ion-icon :icon="compassOutline"></ion-icon>Iniciar Búsqueda
                </button>
            </div>
            <h2 class="list-header">Extras</h2>
            <div class="action-stack">
                <button id="scan-btn" :disabled="isStopButtonDisabled" @click="sendStopToArtifact" class="rune-button full-width">
                    <ion-icon :icon="closeCircleOutline"></ion-icon>Detener Artefacto
                </button>
                <!--<button id="scan-btn" :disabled="isStopButtonDisabled" @click="sendStopToArtifact" class="rune-button full-width">
                    <ion-icon :icon="closeCircleOutline"></ion-icon>Señal de Alerta
                </button>
                <button id="scan-btn" :disabled="isStopButtonDisabled" @click="sendStopToArtifact" class="rune-button full-width">
                    <ion-icon :icon="closeCircleOutline"></ion-icon>Peligro Inminente
                </button>-->
            </div>
            <h2 class="list-header">Estado del Artefacto</h2>
            <p>
                ID Mágico: {{ props.id }}<br><br>
                Versión Mágica: v0.1.1<br><br>
            </p>
        </div>
    <ion-modal ref="modal" trigger="open-modal" :tappable="false" class="arcane-modal" backdropDismiss="false"
      @ionModalWillPresent="eyeModalWillPresent"
      @willDismiss="eyeModalWillDismiss">
      <ion-header>
        <ion-toolbar>
          <ion-title><ion-icon :icon="compassOutline"></ion-icon>Selecciona el Destino</ion-title>
        </ion-toolbar>
      </ion-header>
      <ion-content class="ion-padding">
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

            <button id="scan-btn" :disabled="isSendButtonDisabled" @click="sendDestinationToArtifact" class="rune-button full-width">
                    <ion-icon :icon="checkmarkCircleOutline"></ion-icon>Enviar Destino
                </button>
                <button id="scan-btn" :disabled="isFailButtonDisabled" @click="sendFailToArtifact" class="rune-button full-width">
                    <ion-icon :icon="closeCircleOutline"></ion-icon>Destino Incierto
                </button>
      </ion-content>
    </ion-modal>
    </ion-content>

    <ion-footer class="artifact-footbar">
      <ion-toolbar>
        <!-- Use "expand" to make the button full width -->
         <div class="content-wrapper">
           <div class="action-stack">
             <button id="disconnect-artifacts-btn" :disabled="isDisconnectButtonDisabled" @click="disconnect" class="rune-button rune-button-warn full-width">
               <ion-icon :icon="close"></ion-icon>Desconectar Artefacto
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
  IonModal,
  IonBackdrop,
  IonFooter,
  IonIcon,
  IonItem,
  IonLabel,
  IonPage,
  IonTitle,
  IonToolbar,
  IonPicker, 
  IonPickerColumn, 
  IonPickerColumnOption,
  modalController
} from '@ionic/vue';
import { ref, onMounted } from 'vue';
import { OverlayEventDetail } from '@ionic/core/components';

import { compassOutline, checkmarkCircleOutline, closeCircleOutline, close } from 'ionicons/icons'; // Import specific icons
import { BleClient, textToDataView } from '@capacitor-community/bluetooth-le';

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
const isFailButtonDisabled = ref(false);
const isStopButtonDisabled = ref(false);
const isDisconnectButtonDisabled = ref(false);


  const modal = ref();
  const input = ref();

  const cancel = () => modal.value.$el.dismiss(null, 'cancel');

  const confirm = () => {
    const name = input.value.$el.value;
    modal.value.$el.dismiss(name, 'confirm');
  };

  const eyeModalWillDismiss = (event: CustomEvent<OverlayEventDetail>) => {
    if (event.detail.role === 'confirm') {
      console.log(`Hello, ${event.detail.data}!`);
    }
  };

  const eyeModalWillPresent = () => {
    console.log("Starting destination selection...");
    sendScanToArtifact();
  };

// Access the parameter in your script
console.log('User ID:', props.id);
const statusText = ref('No conectado');
onMounted(() => {
    initializeBluetooth().then(() => {
        connectArtifact(props.id);
    });
})
const directionChanged = (event: any) => {
    selectedDirection.value = event.detail.value;
    console.log('Selected direction:', selectedDirection.value);
};

const placeChanged = (event: any) => {
    selectedPlace.value = event.detail.value;
    console.log('Selected place:', selectedPlace.value);
};

const sendDestinationToArtifact = () => {
  try {
        isSendButtonDisabled.value = true;
        statusText.value = 'Enviando destino...';
    
        const btCommand = `CMD_MOVE_TO_0${selectedPlace.value}_${selectedDirection.value}`;
      sendCommand(btCommand);

  } catch (error: any) {
        console.error('Failed to send destination:', error);
        statusText.value = 'Error al enviar destino';
    } finally {
        isSendButtonDisabled.value = false;
        modalController.dismiss();
    }
};

const sendScanToArtifact = () => {
  console.log('Scanning for artifacts...');
  try {
        isScanButtonDisabled.value = true;
        statusText.value = 'Buscando destino...';
    
        const btCommand = `CMD_SCAN`;
      sendCommand(btCommand);
  } catch (error: any) {
        console.error('Failed to send scan:', error);
        statusText.value = 'Error al enviar escaneo';
    } finally {
        isScanButtonDisabled.value = false;
    }
};


const sendStopToArtifact = () => {
  console.log('Stoping artifacts actions...');
  try {
        isStopButtonDisabled.value = true;
        statusText.value = 'Cancelando acciones...';
    
        const btCommand = `CMD_STOP`;
      sendCommand(btCommand);
  } catch (error: any) {
        console.error('Failed to stop:', error);
        statusText.value = 'Error al detener artefacto';
    } finally {
        isStopButtonDisabled.value = false;
    }
};

const sendFailToArtifact = () => {
  console.log('Destination not found...');
  try {
        isStopButtonDisabled.value = true;
        statusText.value = 'Destino incierto...';
    
        const btCommand = `CMD_LOST`;
      sendCommand(btCommand);
  } catch (error: any) {
        console.error('Failed to stop:', error);
        statusText.value = 'Error al detener artefacto';
    } finally {
        isStopButtonDisabled.value = false;
        modalController.dismiss();
    }
};

    const sendCommand = async (command: string) => {
        try {
            console.log('Sending command:', command);
            const data: DataView = textToDataView(command);
            await BleClient.write(
                props.id,
                ALDRICS_SERVICE,
                ALDRICS_CHARACTERISTIC,
                data
            );
        } catch (error) {
            console.error('Failed to send command:', error);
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