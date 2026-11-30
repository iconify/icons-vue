<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/ipzr_ub5a.css';
import '../../css/b/b10rfubuk.css';
import '../../css/f/fdujfyq_u.css';
import '../../css/f/fmv013bbw.css';
import '../../css/b/b62y8tozp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ipzr_ub5a"/><path class="b10rfubuk"/><path class="fdujfyq_u"/><path class="fmv013bbw"/><path class="b62y8tozp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:clear-formatting" /></template>
