<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wf2thnvuo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wf2thnvuo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:calendar-grid" /></template>
