<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ij7e0bbik.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ij7e0bbik"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:palm-scan" /></template>
