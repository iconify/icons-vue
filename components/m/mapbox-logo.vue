<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r89svacho.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r89svacho"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mapbox-logo" /></template>
