<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/syqpd8brq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="syqpd8brq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:crypto-currency-solana" /></template>
