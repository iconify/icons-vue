<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rzh2cgvok.css';
import '../../css/b/bjnuavsku.css';
import '../../css/g/gwa_t_bbw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rzh2cgvok"/><path class="bjnuavsku"/><line x1="15" x2="20.75" y1="16.5" y2="16.5"/><circle class="gwa_t_bbw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:football-helmet" /></template>
