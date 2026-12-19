<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tvtx2iehh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tvtx2iehh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:mic-ai" /></template>
