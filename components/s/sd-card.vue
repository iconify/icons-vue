<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wgv39ubfy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wgv39ubfy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:sd-card" /></template>
