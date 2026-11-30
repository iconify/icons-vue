<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/m/mvx9yubqc.css';
import '../../css/m/mksvgccyi.css';
import '../../css/m/mpi_5qvrd.css';
import '../../css/k/kji1j2n3z.css';
import '../../css/k/k9x1wwxmj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGLiEendYM" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="mvx9yubqc"/></mask><g mask="url(#SVGLiEendYM)"><path class="mksvgccyi"/></g><path class="mpi_5qvrd"/><path class="kji1j2n3z"/><path class="k9x1wwxmj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mail-question-filled" /></template>
