<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/g4xs6ib7g.css';
import '../../css/b/b9afd49hd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="g4xs6ib7g"/><line x1="4.95" x2="11.05" y1="14.5" y2="14.5"/><line x1="15.5" x2="15.5" y1="4.5" y2="19.5"/><circle class="b9afd49hd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:alphabet" /></template>
