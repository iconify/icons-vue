<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t8liwnpjl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t8liwnpjl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-align-horiz-tl" /></template>
