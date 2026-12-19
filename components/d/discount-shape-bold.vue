<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xjvcenb4v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xjvcenb4v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:discount-shape-bold" /></template>
