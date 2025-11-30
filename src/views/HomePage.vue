<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Cryptocurrency Tracker</ion-title>
        <ion-buttons slot="end">
          <ion-button @click="refreshData" :disabled="loading">
            <ion-icon :icon="refresh" slot="icon-only"></ion-icon>
          </ion-button>
        </ion-buttons>
      </ion-toolbar>
    </ion-header>

    <ion-content>
      <CryptoList 
        :cryptoData="cryptoData"
        :loading="loading"
        :error="error"
        :totalRecords="totalRecords"
        @refresh="fetchCryptoData"
      />
    </ion-content>
  </ion-page>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';
import { 
  IonPage, IonHeader, IonToolbar, IonTitle, IonContent, 
  IonButton, IonIcon, IonButtons 
} from '@ionic/vue';
import { refresh } from 'ionicons/icons';
import CryptoList from '@/components/CryptoList.vue';

// Business Logic terpusat di View
const loading = ref(true);
const error = ref('');
const cryptoData = ref([]);
const totalRecords = ref(0);

const fetchCryptoData = async () => {
  try {
    loading.value = true;
    error.value = '';
    const response = await axios.get('https://api.coinlore.net/api/tickers/');
    const { data } = response.data;
    cryptoData.value = data.slice(0, 10);
    totalRecords.value = data.length;
  } catch (err) {
    error.value = 'Failed to fetch data';
  } finally {
    loading.value = false;
  }
};

const refreshData = () => {
  fetchCryptoData();
};

onMounted(() => {
  fetchCryptoData();
});
</script>