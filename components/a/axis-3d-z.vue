<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yum07eb-m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yum07eb-m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:axis-3d-z" /></template>
