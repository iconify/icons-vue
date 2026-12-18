<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kgu189bjt.css';
import '../../css/c/crebknhmu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kgu189bjt"/><path class="crebknhmu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:water-droplet-duo-stroke" /></template>
