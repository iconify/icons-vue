<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/y4edlk8up.css';
import '../../css/a/a37de9bng.css';
import '../../css/s/s8otp9tmg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><circle class="wm-k y4edlk8up"/><path class="a37de9bng wm-k"/><path class="s8otp9tmg wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:sun-snow" /></template>
