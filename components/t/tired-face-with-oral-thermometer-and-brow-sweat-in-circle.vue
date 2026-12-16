<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qyag2pcjl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="qyag2pcjl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:tired-face-with-oral-thermometer-and-brow-sweat-in-circle" /></template>
