<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rn2g_yb0l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rn2g_yb0l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:arrow-big-left-dash" /></template>
