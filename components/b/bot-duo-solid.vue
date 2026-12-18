<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gvtu8brcf.css';
import '../../css/z/zvpy_2h-p.css';
import '../../css/y/yayr2ec3x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gvtu8brcf"/><path class="zvpy_2h-p"/><path class="yayr2ec3x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:bot-duo-solid" /></template>
