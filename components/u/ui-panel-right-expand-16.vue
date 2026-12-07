<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a5z_d3bka.css';
import '../../css/w/wk8n8abhk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="a5z_d3bka"/><path clip-rule="evenodd" class="wk8n8abhk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qlementine-icons:ui-panel-right-expand-16" /></template>
