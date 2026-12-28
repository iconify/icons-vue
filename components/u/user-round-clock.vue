<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qj3hybbdj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qj3hybbdj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:user-round-clock" /></template>
