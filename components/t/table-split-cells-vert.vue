<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bzmxl-bta.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bzmxl-bta"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-split-cells-vert" /></template>
