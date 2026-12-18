<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/b_oszvbkj.css';
import '../../css/a/a1qxz5bhb.css';
import '../../css/w/w6_e62b1k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b_oszvbkj"/><circle class="a1qxz5bhb"/><path class="w6_e62b1k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:penguin" /></template>
