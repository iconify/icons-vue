<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qtvc0sbdu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qtvc0sbdu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bluetooth-search" /></template>
