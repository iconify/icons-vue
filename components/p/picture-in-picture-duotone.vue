<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/eg58kcn8b.css';
import '../../css/h/h05vz1bgi.css';
import '../../css/j/jq-brsbev.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="eg58kcn8b"/><path class="h05vz1bgi"/><path class="jq-brsbev"/><path class="h05vz1bgi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:picture-in-picture-duotone" /></template>
