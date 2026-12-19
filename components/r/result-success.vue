<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uykx_cbhg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uykx_cbhg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:result-success" /></template>
