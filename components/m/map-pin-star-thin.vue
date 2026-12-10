<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/knjqnlb0m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="knjqnlb0m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:map-pin-star-thin" /></template>
