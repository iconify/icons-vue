<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ea9x8rbpa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ea9x8rbpa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-chamfer-rectangle-right" /></template>
