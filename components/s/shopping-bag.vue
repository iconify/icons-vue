<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yvbma-bzb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yvbma-bzb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shopping-bag" /></template>
