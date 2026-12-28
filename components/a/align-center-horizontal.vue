<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t8340cc2w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t8340cc2w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:align-center-horizontal" /></template>
