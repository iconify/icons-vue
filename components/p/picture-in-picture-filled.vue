<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/z38v33b1p.css';
import '../../css/j/j5v1fcc7y.css';
import '../../css/h/h05vz1bgi.css';
import '../../css/j/jq-brsbev.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="z38v33b1p"/><path class="j5v1fcc7y"/><path class="h05vz1bgi"/><path class="jq-brsbev"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:picture-in-picture-filled" /></template>
