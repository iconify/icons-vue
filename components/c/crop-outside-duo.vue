<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r22w3hvjw.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/psxyxdb3a.css';
import '../../css/h/hyfp0p3mr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r22w3hvjw secondary"/><g class="dt0cm9dhy primary"><path class="psxyxdb3a"/><path class="hyfp0p3mr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:crop-outside-duo" /></template>
