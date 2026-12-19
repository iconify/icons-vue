<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/ljom0lb4w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ljom0lb4w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-gap-right-dot" /></template>
