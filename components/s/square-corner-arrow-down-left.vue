<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xnrp34b0g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xnrp34b0g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-corner-arrow-down-left" /></template>
