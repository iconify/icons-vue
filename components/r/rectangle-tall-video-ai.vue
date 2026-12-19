<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/ze_y7crlf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ze_y7crlf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-tall-video-ai" /></template>
