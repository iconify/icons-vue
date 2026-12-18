<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mqm0neb3m.css';
import '../../css/o/owt_8fbjb.css';
import '../../css/m/mttb9m7hg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mqm0neb3m"/><path class="owt_8fbjb"/><path class="mttb9m7hg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:torus" /></template>
