<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kj_g7_bka.css';
import '../../css/n/neiy6hbeb.css';
import '../../css/z/zlc73tbzk.css';
import '../../css/o/ok219mbzl.css';
import '../../css/j/jzcm0vbrk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="kj_g7_bka"/><line x1="7.25" x2="16.75" y1="7.5" y2="7.5"/><path class="neiy6hbeb"/><line x1="12" x2="12" y1="12.25" y2="14.25"/><path class="zlc73tbzk"/><rect class="ok219mbzl"/><rect class="jzcm0vbrk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:wan" /></template>
