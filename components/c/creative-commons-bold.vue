<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w-tgqsvdd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w-tgqsvdd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:creative-commons-bold" /></template>
