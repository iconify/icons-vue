<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cza9dizin.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cza9dizin"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:box-2-essetional-outline" /></template>
