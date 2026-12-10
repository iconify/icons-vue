<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gg1ldkbns.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="gg1ldkbns"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:map-pin-star" /></template>
