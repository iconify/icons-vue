<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/os3go6osg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="os3go6osg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:text-underline-bold" /></template>
