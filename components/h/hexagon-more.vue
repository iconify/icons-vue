<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zze1xvxcj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zze1xvxcj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-more" /></template>
