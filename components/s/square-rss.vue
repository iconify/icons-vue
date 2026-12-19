<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h_yt0ignq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h_yt0ignq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-rss" /></template>
