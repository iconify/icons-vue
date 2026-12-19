<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j5qdj_brr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="j5qdj_brr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:leaflet-wordmark" /></template>
