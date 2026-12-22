<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r9kpd9bpg.css';
import '../../css/x/xexm4xb3x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":1024,"height":1024};
const content = `<circle class="r9kpd9bpg"/><path class="xexm4xb3x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:amazon-icon" /></template>
