<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ylli5r-qj.css';
import '../../css/a/akqkebvvw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ylli5r-qj"/><path class="akqkebvvw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:pencil-scale-duo-stroke" /></template>
