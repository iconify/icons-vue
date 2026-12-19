<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i77wbbtln.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i77wbbtln"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:message-question-bold" /></template>
