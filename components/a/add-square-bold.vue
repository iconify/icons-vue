<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/skidddqmp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="skidddqmp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:add-square-bold" /></template>
