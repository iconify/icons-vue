<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n_y2s2g5f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n_y2s2g5f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:ferris-wheel-solid" /></template>
