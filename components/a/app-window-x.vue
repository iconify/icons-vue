<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/curou_bcy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="curou_bcy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:app-window-x" /></template>
