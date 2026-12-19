<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/au8yx0b4l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="au8yx0b4l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-radar" /></template>
