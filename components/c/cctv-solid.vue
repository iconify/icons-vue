<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wsa71fjwp.css';
import '../../css/u/utph9bc6y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wsa71fjwp"/><path class="utph9bc6y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:cctv-solid" /></template>
