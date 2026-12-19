<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gl3k-w1lv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gl3k-w1lv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-chamfer-rectangle-left" /></template>
