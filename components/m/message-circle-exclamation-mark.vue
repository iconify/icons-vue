<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dqwp4obzr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dqwp4obzr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-circle-exclamation-mark" /></template>
