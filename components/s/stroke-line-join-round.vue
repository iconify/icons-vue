<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/szzhmhggu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="szzhmhggu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:stroke-line-join-round" /></template>
