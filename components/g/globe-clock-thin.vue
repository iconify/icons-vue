<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pnuu97bwv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="pnuu97bwv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:globe-clock-thin" /></template>
