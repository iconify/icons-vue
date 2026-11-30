<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qephp7b-p.css';
import '../../css/e/evkfo2bbu.css';
import '../../css/c/c438ceftc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="qephp7b-p"/><path class="evkfo2bbu"/><path class="c438ceftc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:pin-filled" /></template>
