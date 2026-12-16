<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/evydwb7lg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="evydwb7lg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:square-play-solid" /></template>
