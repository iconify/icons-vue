<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ivejlgxpv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ivejlgxpv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circles-cover-left-dashed" /></template>
