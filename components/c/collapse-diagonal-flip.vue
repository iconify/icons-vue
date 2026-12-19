<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hurwqt2ne.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hurwqt2ne"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:collapse-diagonal-flip" /></template>
