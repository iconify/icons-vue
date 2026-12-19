<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a6lp6rbde.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a6lp6rbde"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:redo-bold" /></template>
