<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pdhv9ob1k.css';
import '../../css/z/ze6sqvb6e.css';
import '../../css/j/jbj4_26xp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="pdhv9ob1k"/><path class="ze6sqvb6e"/><path class="jbj4_26xp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:star-check-filled" /></template>
