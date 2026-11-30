<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hv3f-ut1d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hv3f-ut1d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:play" /></template>
