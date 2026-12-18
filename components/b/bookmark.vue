<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cxkxl0bpb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cxkxl0bpb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:bookmark" /></template>
