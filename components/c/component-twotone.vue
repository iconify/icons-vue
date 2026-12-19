<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vax-b9b2k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vax-b9b2k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:component-twotone" /></template>
