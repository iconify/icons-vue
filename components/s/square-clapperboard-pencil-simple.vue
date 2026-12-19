<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l11g_sbxp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l11g_sbxp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-clapperboard-pencil-simple" /></template>
