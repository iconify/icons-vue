<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xm4fmvbjl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xm4fmvbjl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:sailboat" /></template>
