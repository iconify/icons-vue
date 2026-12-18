<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipq1z-bjh.css';
import '../../css/g/g3sa_jb8y.css';
import '../../css/d/d14axfbvs.css';
import '../../css/m/mmz6kwbqp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="g3sa_jb8y"/><path class="d14axfbvs"/><path class="mmz6kwbqp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:edit-square" /></template>
