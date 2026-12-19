<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ffrsswbfn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ffrsswbfn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:minus-cirlce-bold" /></template>
