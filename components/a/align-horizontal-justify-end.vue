<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jkhfx1b8m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jkhfx1b8m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:align-horizontal-justify-end" /></template>
