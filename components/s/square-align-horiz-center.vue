<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/swyx5pbje.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="swyx5pbje"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-align-horiz-center" /></template>
