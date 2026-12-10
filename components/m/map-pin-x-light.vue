<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wb57m1bqa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="wb57m1bqa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:map-pin-x-light" /></template>
