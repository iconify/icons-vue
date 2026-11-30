<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pessi9csh.css';
import '../../css/u/ux5rtfbwg.css';
import '../../css/s/s1ogurb9i.css';
import '../../css/b/bofsztbjw.css';
import '../../css/h/h5ljs8bra.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="pessi9csh"/><path class="ux5rtfbwg"/><path class="s1ogurb9i"/><path class="bofsztbjw"/><path class="h5ljs8bra"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sparkles-stars-filled" /></template>
