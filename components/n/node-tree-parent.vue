<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q77n16b2h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q77n16b2h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:node-tree-parent" /></template>
