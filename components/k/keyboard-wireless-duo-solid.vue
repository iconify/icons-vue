<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m8_0hlb1y.css';
import '../../css/v/v936ahbgu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m8_0hlb1y"/><path class="v936ahbgu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:keyboard-wireless-duo-solid" /></template>
