<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lvyfixbeb.css';
import '../../css/i/it90bzuam.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lvyfixbeb"/><path class="it90bzuam"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:arrow-left-duo-stroke" /></template>
