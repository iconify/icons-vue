<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sg54kobrr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sg54kobrr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-element-vert-bottom" /></template>
