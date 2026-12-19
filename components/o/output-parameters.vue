<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r8--a64sa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r8--a64sa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:output-parameters" /></template>
