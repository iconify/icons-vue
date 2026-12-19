<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mfig3nwpw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mfig3nwpw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:voice-square-bold" /></template>
