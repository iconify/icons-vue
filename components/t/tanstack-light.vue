<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/czy-bma8a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":64.04,"height":83.84};
const content = `<path class="czy-bma8a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:tanstack-light" /></template>
