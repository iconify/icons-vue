<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qzq-g5tny.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qzq-g5tny"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:share-2-bold" /></template>
