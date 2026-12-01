<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fhse08b2z.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bk6u9pjor.css';
import '../../css/s/susk6j2ea.css';
import '../../css/y/yq3hc66mn.css';
import '../../css/w/we91f1bzw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fhse08b2z secondary"/><g class="dt0cm9dhy primary"><path class="bk6u9pjor"/><path class="susk6j2ea"/><path class="yq3hc66mn"/><path class="we91f1bzw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:sun-snow-duo" /></template>
