<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e55na7bph.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e55na7bph"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:traffic-sign-straight-curve-left" /></template>
