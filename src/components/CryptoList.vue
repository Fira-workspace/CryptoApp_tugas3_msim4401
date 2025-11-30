<template>
    <div>
        <!-- Loading State -->
        <div v-if="loading" class="ion-text-center ion-padding">
            <ion-spinner name="crescent"></ion-spinner>
            <p>Loading cryptocurrency data...</p>
        </div>

        <!-- Error State -->
        <div v-else-if="error" class="ion-text-center ion-padding">
            <ion-icon :icon="alertCircle" size="large" color="danger"></ion-icon>
            <p>Error: {{ error }}</p>
            <ion-button @click="$emit('refresh')">Try Again</ion-button>
        </div>

        <!-- Data Display -->
        <div v-else>
            <ion-list>
                <CryptoItem v-for="crypto in cryptoData" :key="crypto.id" :crypto="crypto" />
            </ion-list>

            <ion-note class="ion-text-center ion-margin">
                Showing {{ cryptoData.length }} of {{ totalRecords }} cryptocurrencies
            </ion-note>
        </div>
    </div>
</template>

<script setup>
    import {
        IonList,
        IonSpinner,
        IonButton,
        IonIcon,
        IonNote
    } from '@ionic/vue';
    import {
        alertCircle
    } from 'ionicons/icons';
    import CryptoItem from './CryptoItem.vue';

    defineProps({
        cryptoData: Array,
        loading: Boolean,
        error: String,
        totalRecords: Number
    });

    defineEmits(['refresh']);
</script>