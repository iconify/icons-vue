<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m7u6s57wd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m7u6s57wd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:hierarchy-square-2-bold" /></template>
