<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uux50rbqe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uux50rbqe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-circle-left-bold" /></template>
