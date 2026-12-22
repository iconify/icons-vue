<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/c/ccf7drpio.css';
import '../../css/p/pvvvtrbtp.css';
import '../../css/c/cppc_lvvx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="ccf7drpio"/><path class="pvvvtrbtp"/><path class="cppc_lvvx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:wallet-cards" /></template>
