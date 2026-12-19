<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/the-99bsq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="the-99bsq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:loss-function" /></template>
