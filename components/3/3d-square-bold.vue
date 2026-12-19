<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v21xer3gk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v21xer3gk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:3d-square-bold" /></template>
