<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wxmfanvaz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wxmfanvaz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-chevron-down-line" /></template>
