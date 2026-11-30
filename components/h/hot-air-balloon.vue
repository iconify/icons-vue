<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/fb2ngd4wa.css';
import '../../css/j/j58qcnbgd.css';
import '../../css/c/c-ef0jbrz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="fb2ngd4wa"/><path class="j58qcnbgd"/><path class="c-ef0jbrz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hot-air-balloon" /></template>
