<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uqn294drr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uqn294drr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-top-bar-2" /></template>
