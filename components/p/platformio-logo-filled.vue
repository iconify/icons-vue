<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rtdo7j1to.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rtdo7j1to"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:platformio-logo-filled" /></template>
