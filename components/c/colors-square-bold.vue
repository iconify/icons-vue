<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z2j0u2bxk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z2j0u2bxk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:colors-square-bold" /></template>
