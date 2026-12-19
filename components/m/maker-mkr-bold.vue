<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s0l4qlbmd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s0l4qlbmd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:maker-mkr-bold" /></template>
