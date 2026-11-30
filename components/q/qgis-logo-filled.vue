<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e4uq_6b5t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e4uq_6b5t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:qgis-logo-filled" /></template>
