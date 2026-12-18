<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lh2zdobce.css';
import '../../css/p/p0gvqjbqp.css';
import '../../css/s/s44d4s75b.css';
import '../../css/s/s8qxwdbgj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lh2zdobce"/><path class="p0gvqjbqp"/><path class="s44d4s75b"/><path class="s8qxwdbgj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:stethoscope-duo-solid" /></template>
