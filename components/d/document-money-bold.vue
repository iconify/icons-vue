<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c99s65n5r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c99s65n5r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:document-money-bold" /></template>
