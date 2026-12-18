<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kmymdibie.css';
import '../../css/i/inqtsh0ab.css';
import '../../css/l/lu09xt61a.css';
import '../../css/b/bry46ccna.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="kmymdibie"/><path class="inqtsh0ab"/><circle class="lu09xt61a"/><path class="bry46ccna"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:person-dancing" /></template>
