<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y3ebm1q_r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y3ebm1q_r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:moon-twotone" /></template>
