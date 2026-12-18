<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/h_6yerdir.css';
import '../../css/a/ajc5i6bna.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="h_6yerdir"/><path class="ajc5i6bna"/><line x1="18.16" x2="19.88" y1="10.91" y2="10.61"/><line x1="17.12" x2="18.55" y1="15.58" y2="16.59"/><line x1="13.09" x2="13.39" y1="18.16" y2="19.88"/><line x1="8.42" x2="7.41" y1="17.12" y2="18.55"/><line x1="5.84" x2="4.12" y1="13.09" y2="13.39"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:fossil" /></template>
