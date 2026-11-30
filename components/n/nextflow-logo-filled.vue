<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/db9xr8b1t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="db9xr8b1t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:nextflow-logo-filled" /></template>
