<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oo908rbjo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oo908rbjo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:stairs-arrow-down-left" /></template>
