<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zf7hauz3d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="zf7hauz3d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:map-pin-check-bold" /></template>
