<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c628_acvm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c628_acvm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:direct-left" /></template>
