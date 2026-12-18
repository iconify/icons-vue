<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rvv506-nr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="rvv506-nr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:tanium-atlas-dark" /></template>
