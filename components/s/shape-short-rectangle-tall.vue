<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qij2x2b7x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qij2x2b7x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-short-rectangle-tall" /></template>
