<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nysf66g_l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nysf66g_l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:calendar-2-days" /></template>
