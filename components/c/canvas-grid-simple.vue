<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/trbgmfbni.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="trbgmfbni"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:canvas-grid-simple" /></template>
