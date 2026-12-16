<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zmlg4-bgh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zmlg4-bgh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:caravan-gloss" /></template>
