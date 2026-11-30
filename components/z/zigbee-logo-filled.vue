<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gy7ni0pqd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gy7ni0pqd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:zigbee-logo-filled" /></template>
