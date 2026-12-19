<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a7u1q3b6g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a7u1q3b6g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-star-4-round" /></template>
