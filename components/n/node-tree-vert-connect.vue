<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ov9ytgbzy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ov9ytgbzy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:node-tree-vert-connect" /></template>
