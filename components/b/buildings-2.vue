<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yt6rwybhj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yt6rwybhj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:buildings-2" /></template>
