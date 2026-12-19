<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iru_0q87v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iru_0q87v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:motion-keyframe" /></template>
