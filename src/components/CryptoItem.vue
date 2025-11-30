<template>
    <ion-item class="crypto-item">
        <ion-label class="ion-text-wrap">
            <div class="crypto-header">
                <span class="rank-badge">Rank {{ crypto.rank }}</span>
                <span class="currency-name">{{ crypto.name }}</span>
                <span class="currency-label">USD</span>
            </div>

            <div class="crypto-details">
                <div class="symbol-price">
                    <span class="symbol">{{ crypto.symbol }}</span>
                    <span class="price">${{ formatPrice(crypto.price_usd) }}</span>
                </div>
            </div>
        </ion-label>
    </ion-item>
</template>

<script setup>
    import {
        IonItem,
        IonLabel
    } from '@ionic/vue';

    const props = defineProps({
        crypto: Object
    });

    const formatPrice = (price) => {
        const num = parseFloat(price);
        if (num < 1) return num.toFixed(6);
        if (num < 1000) return num.toFixed(2);
        return num.toLocaleString('en-US', {
            maximumFractionDigits: 2
        });
    };
</script>

<style scoped>
    .crypto-item {
        margin: 8px 16px;
        border-radius: 12px;
        box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
        --background: #f8f9fa;
    }

    .crypto-header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 8px;
    }

    .rank-badge {
        background: var(--ion-color-primary);
        color: white;
        padding: 4px 8px;
        border-radius: 12px;
        font-size: 12px;
        font-weight: bold;
    }

    .currency-name {
        font-weight: bold;
        font-size: 16px;
        color: var(--ion-color-dark);
    }

    .currency-label {
        color: var(--ion-color-medium);
        font-size: 14px;
    }

    .symbol-price {
        display: flex;
        justify-content: space-between;
        align-items: center;
    }

    .symbol {
        background: var(--ion-color-light);
        padding: 4px 8px;
        border-radius: 6px;
        font-weight: bold;
        color: var(--ion-color-dark);
    }

    .price {
        font-size: 16px;
        font-weight: bold;
        color: var(--ion-color-success);
    }
</style>