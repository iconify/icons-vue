<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p-epwsb_v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p-epwsb_v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-candlestick" /></template>
