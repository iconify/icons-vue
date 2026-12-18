<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gyr3m6bpp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gyr3m6bpp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:search-question" /></template>
