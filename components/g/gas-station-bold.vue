<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rtlu4sbnn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rtlu4sbnn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:gas-station-bold" /></template>
