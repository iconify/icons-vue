<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/idcy18b1a.css';
import '../../css/s/s3azmuboo.css';
import '../../css/b/beipi3i_n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="idcy18b1a"/><path class="s3azmuboo"/><path class="beipi3i_n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:python" /></template>
