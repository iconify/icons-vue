<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rtp44lbwt.css';
import '../../css/m/mkct7xb0j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rtp44lbwt"/><path class="mkct7xb0j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:rocket-ship-duo-stroke" /></template>
