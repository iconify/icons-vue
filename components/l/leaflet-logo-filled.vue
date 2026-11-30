<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e-cf60bxr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e-cf60bxr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:leaflet-logo-filled" /></template>
