<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q1kydjbsz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q1kydjbsz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-circle-play" /></template>
