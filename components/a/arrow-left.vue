<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w-7l_pb-q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w-7l_pb-q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:arrow-left" /></template>
