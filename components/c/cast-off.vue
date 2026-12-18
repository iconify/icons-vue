<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/b-yq5ht-o.css';
import '../../css/v/v0yfvubhr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b-yq5ht-o"/><circle class="v0yfvubhr"/><line x1="3" x2="21" y1="3" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cast-off" /></template>
