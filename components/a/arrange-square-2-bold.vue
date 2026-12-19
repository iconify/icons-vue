<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e_rkp2w5o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e_rkp2w5o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrange-square-2-bold" /></template>
