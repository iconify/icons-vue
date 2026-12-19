<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zyx5yn8mu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zyx5yn8mu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-video-pencil" /></template>
