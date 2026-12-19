<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g49j3ibex.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g49j3ibex"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:text-block-bold" /></template>
