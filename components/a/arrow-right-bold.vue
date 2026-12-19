<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gs3dlrbxe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gs3dlrbxe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-right-bold" /></template>
