<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lsa2gvb3o.css';
import '../../css/z/zaapd9bsj.css';
import '../../css/u/utph9bc6y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lsa2gvb3o"/><path class="zaapd9bsj"/><path class="utph9bc6y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:cctv-duo-solid" /></template>
