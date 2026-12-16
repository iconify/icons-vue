<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fiikbsb0e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fiikbsb0e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:grid-3x3-solid" /></template>
