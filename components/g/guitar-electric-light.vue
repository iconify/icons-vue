<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mijf96wbd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="mijf96wbd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:guitar-electric-light" /></template>
