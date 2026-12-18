<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i4jms_bob.css';
import '../../css/c/cq8onxbti.css';
import '../../css/h/hr2_g4bvs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3" x2="21" y1="17" y2="11"/><path class="i4jms_bob"/><circle class="cq8onxbti"/><line x1="18.5" x2="18.5" y1="3.5" y2="8.75"/><path class="hr2_g4bvs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:lever" /></template>
