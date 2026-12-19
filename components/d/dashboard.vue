<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fei0_xwgo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fei0_xwgo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:dashboard" /></template>
