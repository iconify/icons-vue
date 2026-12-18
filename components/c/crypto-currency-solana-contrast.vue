<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/esk_9fbkp.css';
import '../../css/m/meeo42bju.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="esk_9fbkp"/><path class="meeo42bju"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:crypto-currency-solana-contrast" /></template>
