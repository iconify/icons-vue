<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/nep__zbol.css';
import '../../css/r/rsxfj4bau.css';
import '../../css/j/jcjp2sb2q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="nep__zbol"/><path class="rsxfj4bau"/><path class="jcjp2sb2q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:battery-filled" /></template>
