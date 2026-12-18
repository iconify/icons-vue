<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qtg_sz5ff.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qtg_sz5ff"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:filter-settings" /></template>
