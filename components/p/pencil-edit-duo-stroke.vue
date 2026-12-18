<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u6dzn1b0r.css';
import '../../css/r/rqtwa1bzy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u6dzn1b0r"/><path class="rqtwa1bzy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:pencil-edit-duo-stroke" /></template>
