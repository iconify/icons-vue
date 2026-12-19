<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rxx7m6b1a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rxx7m6b1a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:shield-cross-bold" /></template>
