<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x1xwf1-3z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x1xwf1-3z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:archive-archive-bold" /></template>
