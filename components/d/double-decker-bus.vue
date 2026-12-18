<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/oxr0bvbat.css';
import '../../css/s/s_wp055nf.css';
import '../../css/x/xenr55hzn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="oxr0bvbat"/><line x1="9" x2="15" y1="17" y2="17"/><circle class="s_wp055nf"/><circle class="xenr55hzn"/><line x1="3" x2="21" y1="8" y2="8"/><line x1="3" x2="21" y1="12.5" y2="12.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:double-decker-bus" /></template>
