<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m7-lqlbgm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m7-lqlbgm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:3d-printer-corexy" /></template>
