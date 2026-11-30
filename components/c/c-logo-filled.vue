<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vw3cm_mnp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vw3cm_mnp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:c-logo-filled" /></template>
