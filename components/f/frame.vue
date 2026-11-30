<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/soo_6ub8w.css';
import '../../css/n/n2e1t4bmw.css';
import '../../css/k/k4ftasb6t.css';
import '../../css/a/a7xitmbfs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="soo_6ub8w"/><path class="n2e1t4bmw"/><path class="k4ftasb6t"/><path class="a7xitmbfs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:frame" /></template>
