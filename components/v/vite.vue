<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l5zitm2qx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":32,"height":32};
const content = `<path class="l5zitm2qx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="material-icon-theme:vite" /></template>
