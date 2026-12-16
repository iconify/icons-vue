<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipq1z-bjh.css';
import '../../css/q/qoiw5mb4k.css';
import '../../css/q/qodfywy8p.css';
import '../../css/i/iqnfnmfdo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="qoiw5mb4k"/><path class="qodfywy8p"/><path class="iqnfnmfdo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="hugeicons:mail-search-01" /></template>
