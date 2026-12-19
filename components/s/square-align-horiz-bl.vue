<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ujj2_xbsq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ujj2_xbsq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-align-horiz-bl" /></template>
