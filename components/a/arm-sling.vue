<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mdd9rz7mo.css';
import '../../css/x/x6dci7t0n.css';
import '../../css/y/yvsf9nbdj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="mdd9rz7mo"/><path class="x6dci7t0n"/><path class="yvsf9nbdj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arm-sling" /></template>
