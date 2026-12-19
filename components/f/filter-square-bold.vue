<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f_8ffsfih.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f_8ffsfih"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:filter-square-bold" /></template>
