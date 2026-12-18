<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yt-a__5wo.css';
import '../../css/v/v6oy_kb6c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yt-a__5wo"/><path class="v6oy_kb6c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:youtube-duo-stroke" /></template>
