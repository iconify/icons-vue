<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/h/h2kxg6bol.css';
import '../../css/t/t9rglm8cj.css';
import '../../css/m/msugu3b0q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="h2kxg6bol"/><path class="t9rglm8cj"/><path class="msugu3b0q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mic-vocal-duotone" /></template>
