<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ewgoc1roz.css';
import '../../css/m/motu5gz9d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ewgoc1roz"/><path class="motu5gz9d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:crypto-currency-usdc-duo-stroke" /></template>
