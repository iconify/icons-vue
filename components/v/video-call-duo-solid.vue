<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qwbqbhfpo.css';
import '../../css/w/wga0aktzd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qwbqbhfpo"/><path class="wga0aktzd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:video-call-duo-solid" /></template>
