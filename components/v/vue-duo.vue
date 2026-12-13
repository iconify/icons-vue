<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qn_dbielq.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/cohh7wp_m.css';
import '../../css/z/z22pa_abe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qn_dbielq secondary"/><g class="dt0cm9dhy primary"><path class="cohh7wp_m"/><path class="z22pa_abe"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:vue-duo" /></template>
