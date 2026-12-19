<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/iaras6but.css';
import '../../css/a/afhjqfces.css';
import '../../css/n/nia64bbvq.css';
import '../../css/h/hewjrdbvy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="iaras6but"/><path class="afhjqfces"/><path class="nia64bbvq"/><path class="hewjrdbvy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:search-status" /></template>
