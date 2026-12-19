<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mpby73bri.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mpby73bri"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:google-bold" /></template>
