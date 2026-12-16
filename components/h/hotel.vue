<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/a_ohvxb4a.css';
import '../../css/t/t90q_ufbw.css';
import '../../css/d/du_-osbpd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="a_ohvxb4a wm-k"/><path class="t90q_ufbw"/><path class="du_-osbpd wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:hotel" /></template>
