<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ifsqc85ca.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ifsqc85ca"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-stacked-plus" /></template>
