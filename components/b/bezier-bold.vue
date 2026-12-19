<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eok4ppbsf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eok4ppbsf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:bezier-bold" /></template>
