<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ofq9asjba.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ofq9asjba"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:home-bold" /></template>
