<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/juus4dbtp.css';
import '../../css/l/lcwmnjbqk.css';
import '../../css/b/b34vusbjx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="juus4dbtp"/><path class="lcwmnjbqk"/><path class="b34vusbjx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:layout-grid-stack-right-solid" /></template>
