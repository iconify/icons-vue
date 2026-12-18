<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hemjizbas.css';
import '../../css/q/qmw07otma.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hemjizbas"/><path class="qmw07otma"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:water-droplet-contrast" /></template>
