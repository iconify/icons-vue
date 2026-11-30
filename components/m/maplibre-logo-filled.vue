<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g0u6fp5wr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g0u6fp5wr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:maplibre-logo-filled" /></template>
