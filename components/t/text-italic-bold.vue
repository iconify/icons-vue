<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l02dafbup.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l02dafbup"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:text-italic-bold" /></template>
