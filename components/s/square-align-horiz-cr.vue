<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u1hc6ibwc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u1hc6ibwc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-align-horiz-cr" /></template>
