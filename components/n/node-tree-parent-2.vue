<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n9vzkfbal.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n9vzkfbal"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:node-tree-parent-2" /></template>
