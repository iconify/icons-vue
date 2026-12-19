<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tkj_-vbyt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tkj_-vbyt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:radar-twotone" /></template>
