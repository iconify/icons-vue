<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y1zlq-yjj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y1zlq-yjj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cloudera-logo" /></template>
