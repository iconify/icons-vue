<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j5lrsacvm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j5lrsacvm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-audio-wave" /></template>
