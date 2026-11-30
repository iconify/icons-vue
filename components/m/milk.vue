<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/yuf9zwh7j.css';
import '../../css/c/cgb9s1byn.css';
import '../../css/z/z47vugbpo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="yuf9zwh7j"/><path class="cgb9s1byn"/><path class="z47vugbpo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:milk" /></template>
