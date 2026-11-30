<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tpb9yx2vx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tpb9yx2vx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:leaflet-logo" /></template>
