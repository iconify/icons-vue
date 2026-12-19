<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wugzz1lqs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wugzz1lqs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-ppt-ai" /></template>
