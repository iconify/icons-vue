<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rx9sr_4cj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rx9sr_4cj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:outlet-type-h-solid" /></template>
