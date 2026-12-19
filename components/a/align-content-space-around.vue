<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ue8x_h3mz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ue8x_h3mz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:align-content-space-around" /></template>
