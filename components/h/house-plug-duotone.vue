<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/y/ylrmp3b-l.css';
import '../../css/f/f1t2ze0jc.css';
import '../../css/o/o6jfyzpxm.css';
import '../../css/f/fz04ghbpm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="ylrmp3b-l"/><path class="f1t2ze0jc"/><path class="o6jfyzpxm"/><path class="fz04ghbpm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:house-plug-duotone" /></template>
