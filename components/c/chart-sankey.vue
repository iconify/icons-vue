<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l33-m0dgb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l33-m0dgb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-sankey" /></template>
